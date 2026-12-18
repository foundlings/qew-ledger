id: 046ergq4q
kind: issue
title: A ledger write holds the lock for minutes on a large ledger: the commit snapshots the whole working copy under the lock
parent: 
needs: 
labels: 
owner: 
priority: 1
created: 2026-12-18T02:25:35Z
discovered_from: 044yr2w56
evidence: pxkynvkz vsnuqqvs tnnzsytr
---
## Where

src/qew/ledger_repo.py LedgerRepo.commit (jj commit), src/qew/replication.py _lock

## Problem

On the foundlings ledger (about 29k items, a 1.5 GB .jj) one 'qew evidence' held the ledger lock for over 8 minutes; its child 'jj commit' alone ran over 47 s, and a concurrent 'qew pr merge' exited 3 after a 600 s lock wait with the forge merge already done. Six agents recording evidence, comments and pr ready each wait minutes. Reported by macos-foundlings, 2026-12-18 about 01:50Z.

## Done when

A trace of one evidence write on a clone of the foundlings ledger names the slow phase; after the fix the lock hold is bounded by the append plus a commit that does not snapshot the whole working copy; a walk pins that concurrent writers do not queue behind each other's snapshot.
