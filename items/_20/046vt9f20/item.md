id: 046vt9f20
kind: issue
title: Rebuild short cached edge records on a matching commit
parent: 
needs: 
labels: 
fields: {"plan":"python-review-7242","scope":"finishable","step":"R8"}
owner: 
priority: 2
created: 2026-12-26T01:35:28Z
discovered_from: 046vsxic4
evidence: syvlkwxymuzmzxmulkqrvnsspvypmqmz wounwwpqqmvmpqkmwzzxwyltoplvsomx
---
## Problem

Search raised IndexError on a valid cache document with one empty record at the current commit.

## Boundary

ledger_index commit reuse only. Keep authoritative input errors loud.

## Done when

Replace one warm record with each of [], [0], [0,0]. Search returns the same IDs as a rebuild and repairs the cache. Malformed source still fails. The healthy head path retains its read budget.

See docs/plans/python-review-7242.md. Use separate failing and passing changes for behavior. Record the observed result alongside the change IDs. File unrelated discoveries separately.
