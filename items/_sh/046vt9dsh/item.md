id: 046vt9dsh
kind: task
title: Pair observed results with delivery evidence
parent: 046vt9dbg
needs: 046vt9doo
labels: 
fields: {"plan":"agent-acceptance","scope":"finishable","step":"A4"}
owner: 
priority: 2
created: 2026-12-26T01:35:28Z
evidence: ymutzqqqxnxxyrnpuvwsztsurvnrqnpu ylxkkwwkvysnumommpqoluxnloruvmyx ypptvlotpyzyvsorxloxvwpyzovlvlvs
---
## Problem

A landed revision cannot establish which acceptance checks passed.

## Boundary

Record observations and enforce them on direct, batch, delivered and quoted completion. Preserve ordinary evidence and supported non-code outcomes.

## Done when

Two checks need two current results. Reopen, amendment, retraction and rewritten proof invalidate stale results. Missing proof or one failed check leaves work open. A valid manual check and code case each finish exactly once.

See docs/plans/agent-acceptance.md. Use separate failing and passing changes for behavior. Record the observed result alongside the change IDs. File unrelated discoveries separately.
