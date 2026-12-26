id: 046vt9e2q
kind: task
title: Run the five acceptance scenarios with a fresh session
parent: 046vt9dbg
needs: 046vt9duu 046vt9e1e
labels: 
fields: {"plan":"agent-acceptance","scope":"finishable","step":"A7"}
owner: 
priority: 2
created: 2026-12-26T01:35:28Z
evidence: vzsqvmtsxlvquzoywvtpymkprozqqsly
---
## Problem

A checklist can look complete without changing how an agent works.

## Boundary

Five offline scenarios in the plan. No production rollout.

## Done when

Publish one table with expected vs observed outcomes, commands and change IDs for all five. Run the full gate. Record failures as separate items and give a go or hold recommendation even on failure.

See docs/plans/agent-acceptance.md. Use separate failing and passing changes for behavior. Record the observed result alongside the change IDs. File unrelated discoveries separately.
