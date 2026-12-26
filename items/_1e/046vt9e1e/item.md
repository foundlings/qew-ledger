id: 046vt9e1e
kind: task
title: Give the next session a bounded handoff
parent: 046vt9dbg
needs: 046vt9dsh 046vt9etv
labels: 
fields: {"plan":"agent-acceptance","scope":"finishable","step":"A6"}
owner: 
priority: 2
created: 2026-12-26T01:35:28Z
evidence: xosqxwlxomlxvrplontvwnyxzypsnpxl rvrkzmxzxswuqnuonwyxoztmzvwkwrur ykqulrxkvoyptruksumwztsnpuzqqwmz
---
## Problem

A resumed agent needs to see remaining checks and distinguish a discovery from a blocker.

## Boundary

Use existing show, triage, plan status, progress and session context. No scheduler, automatic releases or general task scoring.

## Done when

A fresh agent sees the current revision, missing result and next action. Unrelated discovery leaves readiness and scope unchanged. Body text stays out of hooks, prime fits 4096 bytes and hook fits 2000.

See docs/plans/agent-acceptance.md. Use separate failing and passing changes for behavior. Record the observed result alongside the change IDs. File unrelated discoveries separately.
