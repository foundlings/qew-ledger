id: 046p135ga
kind: issue
title: The ledger's prs directory is not an owned directory: qew never recovers PR event files a command left uncommitted
parent: 
needs: 
labels: 
owner: 
priority: 1
created: 2026-12-22T16:53:05Z
evidence: wwxzrmnz zxllszqr
---
## Where

src/qew/ledger_repo.py OWNED

## Problem

OWNED lists items, events, mirrors, baselines, boards, views, proposals but not prs. dirty_owned, the stray sweep and merge ownership checks therefore ignore prs/. foundlings-ledger holds two PR event files that were never committed: a link (045ud3q0j closes PR 10152, 10 Dec) and a mirror event (blocked_by on PR 10703, 19 Dec), so those declarations exist on one machine only.

## Fix

Add prs to OWNED; the next write recovers them.

## Done when

a walk leaves an uncommitted prs/ event file and the next write commits it as a recover
