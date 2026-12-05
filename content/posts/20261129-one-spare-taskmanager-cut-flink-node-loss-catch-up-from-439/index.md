---
title: "One Spare TaskManager Cut Flink Node Loss Catch-Up From 439 s to 29 s"
summary: "I deleted a Kubernetes node under a running Flink job at 50,000 rec/s. Without a spare TaskManager the job caught up in 439 s, with one spare in 29 s, and with a 30 s checkpoint in 27 s."
description: "I deleted a Kubernetes node under a running Flink job at 50,000 rec/s. Without a spare TaskManager the job caught up in 439 s, with one spare in 29 s, and with a 30 s checkpoint in 27 s."
categories: ["Flink", "Kubernetes", "Streaming"]
tags: ["benchmark", "flink", "checkpoint", "kubernetes", "recovery", "kafka-streams"]
date: 2026-12-05
draft: false
showauthor: false
authors:
  - nacisimsek
---

# One Spare TaskManager Cut Flink Node Loss Catch-Up From 439 s to 29 s

A slow restart after a node loss is not only about the minutes the job is down. The real cost is the lag that builds up while it is down and the surge of catch-up output that hits the systems downstream. So I set up a lab to measure exactly that, and to find which settings shrink it.

## The setup

The input is an Apache Kafka 3.9.0 topic with 12 partitions, filled at a steady 50,000 rec/s with uniform random keys. The job keeps a running aggregate per key (count, last event time, source partition, source offset) and writes one output record per input record into a second topic with 12 partitions.

The Flink job is Flink SQL with a GROUP BY on the key, written into an upsert-kafka table (at-least-once). It runs on Ververica Platform 3.1.4 with the engine vera-4.5-jdk11-flink-1.20, parallelism 2, one slot per TaskManager, 2 CPU and 4 GiB per TaskManager, and a 10 s fixed-delay restart. The checkpoint interval is 180 s with a minimum pause of 180 s. The workers run on Kubernetes nodes created by Karpenter, one worker per node.

The measurement is independent of the engine. A checker pod reads the output topic and the input end offsets and records, per second: the output rate, the output latency, the lag per input partition and the replayed records (the same input offset emitted twice).

## Step 1: Delete a node with no spare

The failure is one command against the node of an active TaskManager (one that does not host the JobManager):

```bash
kubectl delete node <node-name>
```

In the first scenario there are only 2 TaskManagers. All 12 partitions stop 2 s after the delete. Flink restarts and asks for one new TaskManager, but that needs a new node, an init container and an image pull. In my run the default slot request timeout of 300 s failed the job once more while the pull was still running, and the next TaskManager registered only after that.

Result: output came back 383 s to 391 s after the delete, new results were up to 398 s late, the job caught up in 439 s (7 min 19 s), 3.06 M records were replayed and the catch-up burst reached 11.8x normal output.

## Step 2: Add one spare TaskManager

The fix for the waiting is to have the replacement already running. In Flink that is one setting, plus the resource allocation strategy:

```yaml
slotmanager.redundant-taskmanager-num: 1
slotmanager.resource-allocation.strategy: DEFAULT
```

{{< alert icon="info-circle" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}
On Ververica Platform 3.1.4 (VERA engine) in application mode, `slotmanager.redundant-taskmanager-num: 1` alone does not create the spare. It also needs `slotmanager.resource-allocation.strategy: DEFAULT`. Without it, the job runs with no spare and no warning.
{{< /alert >}}

Now the job has 3 TaskManagers, two active and one spare. After the same node delete, all 12 partitions still stop at once, but Flink uses the spare instead of waiting for a new node. Output came back 13 s to 20 s after the delete and the job caught up in 29 s in my rerun with new-record latency measured.

![Flink with one spare TaskManager against none: caught up after 29 s instead of 439 s](c3-flink-spare.png)

One detail cost me a run. My first attempt was invalid because the spare was still pulling its image at the moment of the kill. The driver script now waits until all expected worker pods are Running and ready, and checks again right before the delete. A spare that is not ready is not a spare.

## Step 3: Shorten the checkpoint interval

The spare removes the waiting. What is left is the replay: Flink restores from the last checkpoint and emits everything since then a second time. With a 180 s checkpoint, my spare run replayed 1.89 M records and the catch-up burst was 8.1x normal. An earlier spare run with the same checkpoint replayed 4.82 M records and caught up in 38 s. The amount depends on where in the checkpoint cycle the loss lands: the node was deleted about 38 s after a checkpoint in the run I report and about 96 s after one in the earlier run.

So I changed the checkpoint to 30 s with a minimum pause of 10 s and ran the same delete again. The job caught up in 27 s, replayed 0.36 M records and the catch-up burst fell to 4.2x normal. With at-least-once output, that replay reaches downstream as duplicates.

## Results

All runs used 50,000 rec/s and the same node delete, one run each:

```text
run                         caught up   replayed   burst
Flink, no spare, cp 180 s   439 s       3.06 M     11.8x
Flink, 1 spare, cp 180 s    29 s        1.89 M     8.1x
Flink, 1 spare, cp 30 s     27 s        0.36 M     4.2x
```

"Caught up" means the total lag is back under the baseline threshold and the new-record p99 latency stays under the larger of 2x baseline or baseline plus 1 s for 20 s.

## How it compares with Kafka Streams

I ran the same logic in Kafka Streams 4.3.2 with 3 instances, a RocksDB store and at-least-once. With defaults (no standby) the lost instance stopped 6 of 12 partitions, and the group waited for the 45 s session timeout before the rebalance. It caught up in 62 s. With one standby replica and a session timeout of 10 s, 4 of 12 partitions stopped and it caught up in 28 s, with no replayed records.

The two engines fail differently. Flink restarts the whole job, so all 12 partitions stop, but the spare makes that restart fast. Kafka Streams stops only the partitions of the lost instance, but waits for the session timeout. With the settings above, the recovery times are close: 27 s and 29 s for Flink, 28 s for Kafka Streams with a standby and a short timeout.

![Output rate after one node is deleted, Kafka Streams and Flink side by side](c1-output-rate.png)

![Time until the job caught up, per setup](c2-caught-up.png)

## Limits of this test

- One run per setup, and one workload with small state (1 million keys, about 100 MB) on one Kafka broker.
- The node was drained by Karpenter, so the pods got SIGTERM. A hard crash was not tested.
- At-least-once only. Exactly-once was not tested.
- The no-spare run was slower than my earlier 3 min 28 s because the image pull on the new node took longer and ran into the default slot request timeout once.

## What to take from it

1. Measure the lag and the catch-up burst, not only the downtime. Both are what your downstream systems feel.
2. Add one spare TaskManager so the restart does not wait for a new node and an image pull.
3. Set the checkpoint interval to fit your replay budget. A shorter interval replays fewer records.
4. Check that the spare is ready before you test. An earlier run on Ververica Platform 3.1.4 with a slot request timeout of 900000 and a faster image pull measured 3 min 28 s without a spare, so your numbers will depend on your image pull time.

The end state is a job that recovers from a node loss in about half a minute instead of more than 7 minutes, with a catch-up surge that is less than half the size.
