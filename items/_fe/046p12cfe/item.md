id: 046p12cfe
kind: issue
title: A write holds the ledger lock across the network fetch; the fleet's writes queue for minutes
parent: 
needs: 
labels: 
owner: 
priority: 1
created: 2026-12-22T16:52:37Z
evidence: okltusko mvulqpts
---
## Where

src/qew/replication.py _session, ledger_repo.fetch_merge

## Problem

A writing command runs fetch_merge (jj git fetch / git fetch to the ledger remote) while holding the write lock, so each create or evidence holds the lock for the whole fetch. With seven sessions writing, a waiting call takes minutes (macos-foundlings report 2026-12-22: lock held 20 to 30 s per write).

## Fix

Fetch before taking the write lock (under the remote lock only), then merge locally under the write lock; the push stays outside the write lock and skips when another process already pushed every commit.

## Done when

a walk shows a slow fetch does not hold the write lock (a second writer commits while the first fetches), and a push that finds nothing unpushed makes no network call
