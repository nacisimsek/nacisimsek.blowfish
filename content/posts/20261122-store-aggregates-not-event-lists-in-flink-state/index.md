---
title: "Store Aggregates, Not Event Lists, in Flink State"
summary: "A side-by-side of two Flink implementations of the same transaction structuring check: one keeps a per-key event list and rescans it, the other keeps aggregates in map state. How to spot and fix growing state."
description: "A side-by-side of two Flink implementations of the same transaction structuring check: one keeps a per-key event list and rescans it, the other keeps aggregates in map state. How to spot and fix growing state."
categories: ["Flink", "Streaming", "Data Engineering"]
tags: ["tutorial", "flink", "state", "map-state", "stream-processing", "kafka"]
date: 2026-11-22
draft: false
showauthor: false
authors:
  - nacisimsek
---

# Store Aggregates, Not Event Lists, in Flink State

Most Flink state problems do not start with a bad design decision. They start with the first version that works. You key the stream, you put every event into a list, and on each new event you loop over the list and decide. The output is correct, the demo passes, and nobody looks at state again until checkpoints grow and latency drifts up.

In a recent Coffee Corner session I showed this on a set of banking and regulatory scenarios, each built twice: a naive version and an optimized version. This post follows the first scenario, because it shows the pattern most clearly. The same idea repeats in the others.

## The scenario: structuring

Structuring (sometimes called smurfing) means a customer splits one large transfer into several smaller transfers that stay just below a reporting threshold. A single transfer looks harmless. The suspicious part is the series of transfers around the band just under the threshold.

The setup in the demo is a normal streaming one. Transaction events come from Kafka, rule updates come from a compacted Kafka topic, and a Flink monitor job holds the keyed state per customer. Rule changes are applied in real time without stopping the job.

## The naive version

The naive monitor does this for each customer key:

1. Append every incoming transaction to a list in state.
2. On each new event, rescan the whole list.
3. Count and sum the transfers that fall into the suspicious band.
4. Raise an alert when the pattern matches.

This is correct. It is also a state that only grows, and every event pays for a full pass over history. The cost scales with the length of the list, not with the question you are asking.

## The optimized version

The question is never "what are all the transactions?" The question is "how many transfers fell into the band, and what is their total?" Those are aggregates, and an aggregate can be updated in place.

The optimized monitor does this instead:

1. Keep aggregated values in map state, not a list of events.
2. For each new event, check directly whether it falls into the relevant band or threshold.
3. If it does, update the aggregate for that key.
4. Evaluate the alert condition from the aggregate, with no rescan.

In the demo, the optimized version used less state and had lower latency. The number I mentioned was about 13% smaller state. Treat that as a result from one demo scenario, not as a benchmark. Your own ratio depends on your event shape, your retention and how much of each event you really need.

## The same idea in the other scenarios

The principle is "store only what you need", and it showed up in several forms:

- Sanction list updates: the naive job kept full rules as raw text and compared them against transaction data. The optimized job parsed the rule once, kept only the relevant information and stored customer identifiers in a map-based structure. Rule updates were broadcast to all parallel subtasks with broadcast state.
- Anomaly detection with a model: instead of rescanning the full payment history, the optimized job kept aggregated customer features in state and updated the scores incrementally.
- Deduplication: the naive version used value state. The optimized version used map state to track seen event IDs, which filters duplicates when an upstream system replays events.
- Pattern logic: the naive version stored many events and custom timers and searched old sequences by hand. The optimized version described the pattern with Flink CEP and let it do the matching.

## How to find this in your own job

You do not need a new tool to start. Walk through your stateful operators and ask these questions:

1. What does this state hold, and which question does the operator answer with it? If the answer needs only a count, a sum or a last value, a list of events is too much.
2. Is there a loop over state on every event? That is the signature of a rescan.
3. Do you store raw input (full text, full payloads) when you could parse once and keep only the derived fields?
4. Do you use many timers where a pattern or a single deadline would do? Use timers carefully.
5. Can upstream replay events? Then keep deduplication state, and prefer map state keyed by event ID.

Then compare before and after in the Flink UI and metrics: state size, checkpoint size, operator busy time, backpressure and latency. In the demo I looked at P50 and P95 latency, and projected growth under load. I also noted that optimized jobs can recover faster from failures and snapshots than naive ones, because there is less state to restore.

{{< alert icon="info-circle" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}
The right state primitive depends on the use case. Map state is not always better than a list. If you truly need every event in order, keep it, but then decide how long you keep it.
{{< /alert >}}

## Takeaway

A growing list per key is the most common way state gets bigger than it needs to be. Ask what the operator really needs to know, keep that as an aggregate in map state, and check the result against state size, checkpoint size and latency. Store only what you need, parse once, and use the primitive that fits the question.
