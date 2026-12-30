---
layout: default
title: Rethinking Full Page Writes in PostgreSQL
date: 2026-12-28 00:00:00 +0800
category: knowledge
tags: [postgresql]
lang: en
---
A single row update can put an entire page into WAL. Could we keep a recoverable copy in the data file instead? I built Umbra to explore that question.

## What can go wrong with one write?

Imagine a PostgreSQL buffer holding an 8 KiB page. A transaction updates a tuple, PostgreSQL flushes the corresponding write-ahead log (WAL), and the buffer eventually goes to disk. Power fails halfway through the page write.

The page header might now contain the new log sequence number (LSN) while the tuple still contains the old bytes. This is a **torn page**. Even deciding whether the change has already been applied can be unsafe. A WAL record describing just the tuple change cannot generally reconstruct unrelated parts of a damaged page.

With full-page writes (FPW) enabled, the first WAL-logged change to an existing page after a checkpoint normally includes a **full-page image (FPI)**. During replay PostgreSQL can restore that image and apply subsequent changes. The [PostgreSQL reliability documentation](https://www.postgresql.org/docs/current/wal-reliability.html) explains the underlying storage assumptions.

The cost depends on which blocks we touch. Updating one hot page a thousand times in a checkpoint interval can incur just one such image. Updating a thousand distinct pages once each can incur a thousand. That difference led me to look at where the recoverable copy lives.

## Keeping the block number stable

In [Umbra]({{ site.umbra }}), a buffer can still refer to logical block 42 while the storage manager directs writes to different physical slots. Suppose slot A holds the version needed by the last completed checkpoint. Writing a newer version to B leaves A intact even if the write to B tears.

For an eligible change, recovery can start from the preserved version and replay WAL. The mapping must itself be recoverable. Keeping A buys us nothing if a crash leaves recovery unable to find it.

## Why three slots?

Consider a block that changes again while a checkpoint is in progress. In this example the slots have three different jobs.

| Slot | What it holds |
|:-----|:--------------|
| A | Baseline for the last completed checkpoint |
| B | Version needed by the checkpoint in progress |
| C | Destination for newer changes |

If the system crashes before the checkpoint completes, recovery may still need A. Once the checkpoint completes, B can become the baseline. Writing C must be safe in either case. The roles rotate across generations. These are physical page versions, separate from the tuple versions used for MVCC.

Three slots simplify the overlap case. They consume space, and remapping can scatter neighboring blocks. Tracking which slot is safe to read or reuse also adds metadata work.

## What the first TPC-C runs measured

In my [August 2026 pgsql-hackers RFC]({{ site.rfc }}), I reported runs with 800 warehouses and 400 clients, a two-minute warm-up and a 20-minute measurement period. The checkpoint interval was four minutes with `checkpoint_completion_target = 0.9`.

| System | FPW | tpmC | WAL bytes / NewOrder |
|:-------|:----|-----:|---------------------:|
| PostgreSQL | on | 254,422.92 | 38,318.65 |
| PostgreSQL | off | 529,109.08 | 8,056.66 |
| Umbra | on | 557,536.23 | 8,002.68 |

With FPW enabled in both systems, Umbra generated about **79% less WAL per NewOrder** in this experiment. The FPW-off run helps estimate how sensitive the workload was to image logging. It provides no assurance of comparable crash protection.

These figures describe the prototype tested for the RFC. I haven't established that the linked branch reproduces them. The report gives no run-to-run variance, so I would draw little from the small WAL difference between Umbra and the FPW-off run. WAL bytes also exclude data-file and mapping writes.

The next question I'd test is what happens when a crash interrupts the transition from A to B. I'd inject failures on either side of checkpoint completion and verify which baseline recovery selects and whether replay restores the committed changes. Throughput alone cannot answer that question.
