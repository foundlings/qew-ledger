id: 046vt9dfb
kind: task
title: Review a proposed plan before filing it
parent: 046vt9dbg
needs: 
labels: 
fields: {"plan":"agent-acceptance","scope":"finishable","step":"A1"}
owner: 
priority: 2
created: 2026-12-26T01:35:28Z
evidence: ltsystkrwzostuowwppwkklzukmlzmqx rlxksxktklrvosoqukrrplnlmwpoznvl
---
## Problem

An empty Done when heading passes triage. A file rejects done_when while companion flags can be ignored.

## Boundary

Read-only plan review and common validation of proposed entries. No new on-disk state.

## Done when

Run the intake matrix in Phase 1 against direct input and JSON. Report each missing fact by row, accept count and manual examples, refuse mixed sources, and leave all ledger files untouched.

See docs/plans/agent-acceptance.md. Use separate failing and passing changes for behavior. Record the observed result alongside the change IDs. File unrelated discoveries separately.
