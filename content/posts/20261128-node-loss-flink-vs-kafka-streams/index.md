---
title: "A Node Is Lost: How Long Until Flink and Kafka Streams Catch Up?"
summary: "I deleted a Kubernetes node under the same streaming job on Flink and on Kafka Streams and measured the stop, the lag, the replay and the catch-up burst. The engines lose time in different places, and each has one or two settings that decide it."
description: "Node loss on Kubernetes, measured: Flink on Ververica Platform 3.1.4 against Kafka Streams 4.3, with spare TaskManagers, standby replicas, checkpoint interval and session timeout."
categories: ["Flink", "Kafka", "Kubernetes"]
tags: ["benchmark", "kafka-streams", "karpenter", "checkpoint", "ververica"]
date: 2026-11-28
draft: true
showauthor: false
authors:
  - nacisimsek
---
# A Node Is Lost: How Long Until Flink and Kafka Streams Catch Up?

In an earlier post I showed that one spare TaskManager brings a Flink job back after about 20 seconds when a Kubernetes node disappears, instead of more than 3 minutes. A reader asked the better question: the stop itself is rarely the expensive part. The expensive part is the lag that builds up and the catch-up burst that hits downstream services afterwards. How long did the backlog take to drain?

I had only timed until the job ran again. So I built a small lab and measured the full picture on two engines: Apache Flink on Ververica Platform 3.1.4 and Kafka Streams 4.3. Same Kafka topic, same logic, same failure.

## The short answer

- Kafka Streams pauses only the partitions of the lost instance. The rest keep flowing with normal latency, so the loss never looks like downtime. The paused partitions wait for the consumer session timeout (45 s by default) and then build up lag.
- Flink restarts the whole job from the last checkpoint. A spare TaskManager decides how long the job stands still. The checkpoint interval decides how much data is processed and sent a second time.
- Both engines catch up at up to 12 times the normal output rate. That burst is what downstream systems have to absorb.
- With the right settings both were back to normal after about 27 to 28 seconds. With defaults it was about 1 minute for Kafka Streams and more than 7 minutes for Flink without a spare.

## How each engine reacts to a lost node

### Kafka Streams

A Kafka Streams application is a consumer group. Each instance owns some tasks, and each task owns one input partition and its state store. When an instance is lost:

1. The group has to notice. With the default classic group protocol, `KafkaStreams.close()` does not leave the group, even on a clean SIGTERM (the default close option is `REMAIN_IN_GROUP`). So the group waits for `session.timeout.ms`, which is 45 s by default.
2. The group rebalances. Streams uses cooperative rebalancing only, so the tasks on the other instances keep running. Only the moved tasks stop.
3. The new owner needs the state. Without standby replicas (`num.standby.replicas` is 0 by default) it rebuilds the store from the changelog topic before it processes anything. With a standby, the state is already there.
4. The new owner continues from the last committed offset. A clean shutdown commits first, so nothing is replayed. After a hard crash, up to one commit interval (30 s with at-least-once) is processed again.

I checked these defaults in the Kafka 4.3.2 source, not only in the docs.

### Flink

A keyed Flink job has an all-to-all shuffle between the source and the aggregation, so the whole job is one failover region. When a TaskManager is lost:

1. The JobManager notices within about a second and restarts all tasks.
2. The job needs free slots again. Without a spare it waits for Kubernetes: a new node, the engine image pull, the TaskManager start. With a spare TaskManager the slots are already there.
3. All tasks restore from the last completed checkpoint and read the input again from the offsets stored in it. Everything after that checkpoint is processed again, and with an at-least-once sink it is also sent again.

{{< alert icon="info-circle" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}
On Ververica Platform 3.1.4 (VERA engine) in application mode, `slotmanager.redundant-taskmanager-num: 1` alone does not create the spare. It also needs `slotmanager.resource-allocation.strategy: DEFAULT`. Without it, the job runs with no spare and no warning.
{{< /alert >}}

## Test setup

- Amazon EKS with Karpenter. Workers ran on their own node pool, one worker per node (m5/m6i/m6a/m7i xlarge, on-demand).
- One Kafka broker (3.9.0) on a node that was never touched. Input topic with 12 partitions, a producer at a steady 50,000 records/s, 1 million keys.
- The same logic in both engines: a running aggregate per key (count, last event time) that emits one output record per input record. At-least-once in both.
- Flink: Ververica Platform 3.1.4, VERA engine on Flink 1.20, Flink SQL `GROUP BY` into an `upsert-kafka` sink, parallelism 2, one slot per TaskManager, 2 CPU and 4 GiB per TaskManager, fixed-delay restart of 10 s.
- Kafka Streams 4.3.2: 3 instances, 2 stream threads each, 2 CPU and 4 GiB each, RocksDB store with caching off so it also emits one record per input record.
- Failure: `kubectl delete node` on the node of a worker with active tasks. Karpenter drains the node and terminates the instance, the same path as a real node disruption.
- Measurement outside both engines: a checker reads the output topic (broker append time) and the input end offsets every second. Per second it records the output rate, the latency of new results, the lag per input partition, how many partitions produce nothing, and how many records were sent twice.

The Flink settings for the spare variants:

```yaml
slotmanager.redundant-taskmanager-num: 1
slotmanager.resource-allocation.strategy: DEFAULT
execution.checkpointing.interval: 180 s   # 30 s in the last variant
execution.checkpointing.min-pause: 180 s  # 10 s in the last variant
```

The Kafka Streams settings for the tuned variants:

```properties
num.stream.threads=2
num.standby.replicas=1
# last variant only:
consumer.session.timeout.ms=10000
```

## Results

All runs at 50,000 records/s with one node deleted. One run per setup, two for Flink with a spare and 180 s checkpoints.

| Setup | Partitions stopped | Running again after | Caught up after | New results late, max | Records sent again | Catch-up burst |
|---|---|---|---|---|---|---|
| Kafka Streams, defaults | 6 of 12 | 48 to 54 s | 62 s | 54 s | 0 | 4.3x |
| Kafka Streams, 1 standby | 6 of 12 | 46 to 50 s | 57 s | 49 s | 0 | 4.2x |
| Kafka Streams, 1 standby, 10 s session timeout | 4 of 12 | 11 to 15 s | 28 s | 15 s | 0 | 1.6x |
| Flink, no spare, 180 s checkpoints | 12 of 12 | 383 to 391 s | 439 s | 398 s | 3.1 M | 11.8x |
| Flink, 1 spare, 180 s checkpoints (run 1) | 12 of 12 | 13 to 21 s | 38 s | not measured | 4.8 M | 10.1x |
| Flink, 1 spare, 180 s checkpoints (run 2) | 12 of 12 | 13 to 20 s | 29 s | 25 s | 1.9 M | 8.1x |
| Flink, 1 spare, 30 s checkpoints | 12 of 12 | 13 to 21 s | 27 s | 21 s | 0.36 M | 4.2x |

"Caught up" means the total lag is back to its normal level and new results are back to normal latency, and both stay there for 20 s. "Catch-up burst" is the highest 5-second output rate after the loss divided by the normal output rate.

![Output rate after one node is deleted, four setups](c1-output-rate.png)

![Time until the job caught up, per setup](c2-caught-up.png)

![Flink with one spare TaskManager against none](c3-flink-spare.png)

## What the numbers show

**Kafka Streams hides the stop, the session timeout sets it.** In every Kafka Streams run, half or a third of the partitions kept running at normal latency while the others stood still. The rebalance came when the session timeout ran out: at about +45 to 47 s with defaults, at +10.5 s with a 10 s timeout. The short dip around +50 s in the 10 s timeout run is the next rebalance, when the replacement pod joined the group: one partition paused for 3 s. The standby saved the state restore, but here the restore was only 3 to 5 s (about 830,000 changelog records per store), because the state is small. With gigabytes of state per store, the restore grows with it, and the standby matters much more.

**Flink stops everything, the spare sets how long.** Without a spare, the job waited for a new node and a multi-gigabyte engine image pull. The first replacement TaskManager was still pulling when Flink's default `slot.request.timeout` (300 s) ran out, so the job restarted once more and ran again after 6 min 23 s. In my earlier post the same loss took 3 min 28 s, with a faster pull and a longer slot timeout. With a spare, all partitions ran again after 13 to 21 s in every run.

**The checkpoint interval sets the replay and the burst.** With 180 s checkpoints, the two Flink runs with a spare re-sent 1.9 M and 4.8 M records. The amount depends on where in the checkpoint cycle the failure lands. That replay came out at 8 to 10 times the normal rate, and with an at-least-once sink downstream receives it as duplicates. With 30 s checkpoints it was 0.36 M records and a 4x burst, and the job caught up after 27 s.

**Drain time follows a simple rule.** The backlog is the time the job stood still plus the replay window, times the input rate. The engine works it off with its spare capacity: drain time is about backlog divided by (maximum throughput minus input rate). In this lab both engines had plenty of headroom (Kafka Streams about 4x after the loss, Flink about 10x), so the drain took seconds. With less headroom the same backlog takes much longer, and the burst downstream is flatter but longer.

## Settings I would start with

For Flink on Kubernetes:

- Run one spare TaskManager. On Ververica Platform 3.1.4 set both `slotmanager.redundant-taskmanager-num: 1` and `slotmanager.resource-allocation.strategy: DEFAULT`.
- Pick the checkpoint interval with the replay in mind, not only the checkpoint cost. It is the upper limit of what is processed and sent again after every failure.
- Without a spare, keep `slot.request.timeout` above the time a new node needs to start and pull the image, or a slow pull turns into a second restart.

For Kafka Streams:

- Use `num.standby.replicas: 1` once the state is large enough that a changelog restore takes longer than you want to wait.
- Look at the session timeout. 45 s is the default stop for every lost instance. A lower value shortens it, but too low a value causes rebalances during long GC pauses or slow networks.
- With recent Kafka 4.x brokers, the new Streams group protocol (`group.protocol=streams`) leaves the group on shutdown. I could not test it here because the lab broker was 3.9.

For both: plan for the catch-up burst downstream. In these runs it was up to 12 times the normal rate for several seconds. A sink that cannot take that needs headroom, back pressure or a rate limit.

## Limits of this test

- One run per setup (two for Flink with a spare), one workload with small state (1 million keys), one broker.
- The node was drained by Karpenter, so the pods got SIGTERM. A hard crash was not tested; Kafka Streams would then replay up to one commit interval.
- At-least-once only. Exactly-once changes when results become visible downstream and was not part of this test.
- A Kafka Streams instance that joins last can hold no active tasks for a while (it gets them at the next probing rebalance, every 10 minutes by default). One first attempt deleted such an idle instance; I discarded it and repeated the run. In all runs above the deleted instance had 4 or 6 active tasks.

## Summary

Both engines lose time in different places. Kafka Streams pauses part of the partitions and waits for the session timeout. Flink pauses the whole job and replays from the last checkpoint. A standby plus a shorter session timeout on one side, and a spare TaskManager plus a shorter checkpoint interval on the other, brought both back to normal in under 30 seconds in this lab.
