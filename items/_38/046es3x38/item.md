id: 046es3x38
kind: issue
title: pr merge gates the head it fetched first, then merges the forge's current head: pin the checked sha
parent: 
needs: 
labels: 
owner: 
priority: 1
created: 2026-12-18T02:38:32Z
discovered_from: 046ergq4q
evidence: smsqummx wyrkwlyr tnprlznz
---
## Where

src/qew/cmd_pr.py pr merge, the forge merge call (forge.Forge merge_pull_request), GitHub merge API sha field

## Problem

qew pr merge N gates the head it fetched at the start, then merges the forge's CURRENT head, so a push made during the gate merges unchecked code; foundlings #7694 did exactly that (reported by macos-foundlings, ledger item 044st890z there).

## Done when

The forge merge is given the gate-checked head sha (GitHub merge API sha field; the other forges' equivalent where they have one) and a moved head is refused with a message naming both shas, nothing merged; a walk over the fake forge pushes during the gate and pins the refusal; a forge without a sha parameter re-reads the head just before merging and refuses on a difference.
