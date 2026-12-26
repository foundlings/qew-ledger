id: 046vt9f1f
kind: issue
title: Keep discovery links on JSON round trips and avoid repeated export sorting
parent: 
needs: 
labels: 
fields: {"plan":"python-review-7242","scope":"finishable","step":"R7"}
owner: 
priority: 2
created: 2026-12-26T01:35:28Z
discovered_from: 046vsxic4
evidence: skqnxryqpnwqtuwuwzkkvmyyulvylztw ymptvlqvprprorpttyyssmqxuowwmolu
---
## Problem

JSON export dropped discovered_from. Ordering 100 independent items evaluated 5050 sort keys.

## Boundary

cmd_transfer JSON ordering and optional origin only. Preserve the Markdown format and mixed-edge tie rule.

## Done when

Export then recreate in a fresh ledger and compare origin plus order. Preserve rows without origin, mixed cycles and tie order. At 1000 independent items make at most 3000 sort-key calls inside as_specs.

See docs/plans/python-review-7242.md. Use separate failing and passing changes for behavior. Record the observed result alongside the change IDs. File unrelated discoveries separately.
