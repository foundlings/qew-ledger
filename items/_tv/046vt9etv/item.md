id: 046vt9etv
kind: issue
title: Use PR link roles for merge reminders and stale claims
parent: 
needs: 
labels: 
fields: {"plan":"python-review-7242","scope":"finishable","step":"R4"}
owner: 
priority: 1
created: 2026-12-26T01:35:28Z
discovered_from: 046vsxic4
evidence: vrlnktyuykorwylszrpylqmrmzzyzzpk vtxmupxysnlvyxrrswslmtowmpmrstrw
---
## Problem

A merged remains host was told to complete its partial work while the actual closes item was done.

## Boundary

Hook, stale readouts and progress stage. Use the existing PR lookup and keep legacy semantics.

## Done when

Fake PR with remains host and another closes item produces zero completion hints for remains or related. Pending closes gets one correct hint. Repeat for hostless, legacy and unreachable forge.

See docs/plans/python-review-7242.md. Use separate failing and passing changes for behavior. Record the observed result alongside the change IDs. File unrelated discoveries separately.
