id: 046vt9dks
kind: task
title: Preserve a reviewed scope across retries and edits
parent: 046vt9dbg
needs: 046vt9dfb 046vt9f0o
labels: 
fields: {"plan":"agent-acceptance","scope":"finishable","step":"A2"}
owner: 
priority: 2
created: 2026-12-26T01:35:28Z
evidence: msxylzptsmxnxuspulvxnzxmnlytoynm yokstsslrnyuoknwwmxyoutrkyvwxzun uspuouvxmmlprxypystuqzwnntzqqvql
---
## Problem

A Markdown body can change after planning. Readers need one durable revision to cite.

## Boundary

Opt-in event storage, validation, folding, transfer and explicit amendment only. No automatic migration.

## Done when

Round-trip goal, finishable and exception on all three kinds. Replaying a plan creates zero new events. Concurrent amendments produce a visible conflict and resolution. Legacy fixture bytes stay unchanged.

See docs/plans/agent-acceptance.md. Use separate failing and passing changes for behavior. Record the observed result alongside the change IDs. File unrelated discoveries separately.
