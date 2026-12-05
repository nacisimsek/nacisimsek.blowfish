---
title: "Three Fixes That Got a Shared Streaming Lab Ready for 40 Parallel Users"
summary: "A shared streaming lab was retested with 40 seats at once. Three fixes made it hold: Postgres for the dashboard database, a sized catalog connection pool with a patient liveness probe, and disk IOPS raised online."
description: "A shared streaming lab was retested with 40 seats at once. Three fixes made it hold: Postgres for the dashboard database, a sized catalog connection pool with a patient liveness probe, and disk IOPS raised online."
categories: ["Data Engineering", "Kubernetes", "Streaming"]
tags: ["tutorial", "load-testing", "grafana", "postgres", "connection-pool", "kubernetes", "ebs"]
date: 2026-11-15
draft: false
showauthor: false
authors:
  - nacisimsek
---

# Three Fixes That Got a Shared Streaming Lab Ready for 40 Parallel Users

A hands-on streaming lab is comfortable to test with one user. You click through the steps, everything is green, and you assume the lab is ready. The trouble starts when 40 people run the same steps at the same moment, because every shared component now sees concurrent writes, concurrent connections and concurrent disk traffic.

I ran a retest with 40 seats working in parallel against one shared environment on Kubernetes. Three shared components needed a fix before the lab held all 40 seats. The streaming logic needed none. Below is each fix with the values that worked, so you can check the same places before your own multi-user lab or workshop.

## The test setup

Each seat gets its own organization in a dashboard tool, its own tables in an Iceberg catalog, and its own SQL sessions. A script creates the seats, and a probe walks through the lab steps for every seat at once. The goal of the probe is not to measure speed. It is to find the first thing that fails when everybody acts together.

## The three fixes

1. Move the dashboard database from SQLite to Postgres.
2. Size the catalog connection pool and make the liveness probe patient.
3. Raise disk IOPS online.

## Step 1: Move the dashboard database from SQLite to Postgres

Grafana was running on its default SQLite database. When 42 dashboard imports ran in parallel, 2 to 3 dashboards ended up without permissions. I reproduced it twice, so it was not bad luck. SQLite is a single-file database with limited write concurrency, and a burst of imports that also write permission rows is exactly the kind of load that exposes it.

I created a dedicated database for Grafana on a Postgres instance that already existed in the environment and pointed Grafana at it. After the switch, the same parallel import produced 0 dashboards without permissions.

Two details around this change are worth writing down:

- The organization mapping is resolved when Grafana starts. So the script that adds seats now restarts Grafana after it creates the organizations.
- When seats are removed, the Grafana user must be removed too. An old identity left behind from the identity provider blocked the new login of the same person on the next run.

## Step 2: Size the catalog connection pool and the liveness probe

The Iceberg REST catalog is shared by every seat. During the table creation step, pool exhaustion made that step fail on 33 of 40 seats. It got worse because the liveness probe saw the catalog struggling and restarted the pod in the middle of table creates, which turned a slow period into an outage.

Two changes fixed it. First, the pools were made larger. Second, the probe was made more patient so that a busy catalog is not mistaken for a dead one. The values that worked for 40 seats were these:

```text
read pool: 30
write pool: 30
acquire timeout: 30 s
liveness window: 3 minutes
```

These numbers are a starting point for this lab, not a rule. The principle is to size the pool for the number of concurrent clients, give waiting clients a timeout that fits the slowest healthy operation, and make the liveness check slower than the longest busy period you expect.

{{< alert icon="info-circle" cardColor="#3ae6da" iconColor="#0f172a" textColor="#0f172a" >}}
A liveness probe that restarts a pod under load can hide the real cause. Look at pool metrics and acquire timeouts before you blame the application.
{{< /alert >}}

## Step 3: Raise disk IOPS online

The object storage disk and a second disk used by the SQL side were the next pressure points. On Kubernetes with the EBS CSI driver, a VolumeAttributesClass lets you change the volume parameters without recreating the volume. I defined classes for the two disks:

```text
object storage disk: gp3, 12000 IOPS, 500 MB/s
second disk: gp3, 6000 IOPS, 500 MB/s
```

The change is applied online through the CSI driver, so the lab kept running while the volumes were upgraded. Higher IOPS costs more, so I treat it as temporary: the base class goes back after the event.

## Step 4: Keep the retest as a routine

The most useful part was not any single fix. It was the habit of repeating the full 40 seat run after each change and watching what moved. Fixing the dashboards did not change the catalog failure, and fixing the pool did not change the disk behavior. Each layer needed its own pass.

## What I would check in your lab

- Which shared component uses an embedded database, and what happens when many clients write at once?
- What is the pool size of every shared service, and does it match the number of seats?
- Could a health probe restart a service while it is busy?
- Can the storage volumes be resized or tuned online, and who changes them back?

## Outcome

After the changes, the dashboards imported with 0 permission problems, the catalog stopped failing under parallel table creates, and the disks had room for the traffic. The streaming part of the lab was never the weak point. The shared plumbing was, and a parallel retest is the only way I found to see it before the participants do.
