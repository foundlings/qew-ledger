id: 046vt9e6q
kind: issue
title: Stop a failed forge pull from overwriting an unseen edit
parent: 
needs: 
labels: 
fields: {"plan":"python-review-7242","scope":"finishable","step":"R1"}
owner: 
priority: 1
created: 2026-12-26T01:35:28Z
discovered_from: 046vsxic4
evidence: tkxqmmvmzmzqpovvltvwtlmtoovuyupn vorqmprzzsnmzplrzrtzlxmusxqzuvzx
---
## Problem

A scoped GET failed with 503, then PATCH replaced the remote title and sync exited zero.

## Boundary

cmd_sync and pull reports, scoped and full, local HTTP fakes only. Keep independent targets running.

## Done when

A failed pull produces nonzero status and zero issue writes to that target. A healthy target still syncs. Retry observes the remote edit. Pin rate-limit and unsupported behavior separately.

See docs/plans/python-review-7242.md. Use separate failing and passing changes for behavior. Record the observed result alongside the change IDs. File unrelated discoveries separately.
