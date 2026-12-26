id: 046vt9f0o
kind: issue
title: Validate plan references and reserve explicit IDs before applying
parent: 
needs: 
labels: 
fields: {"plan":"python-review-7242","scope":"finishable","step":"R6"}
owner: 
priority: 2
created: 2026-12-26T01:35:28Z
discovered_from: 046vsxic4
evidence: rzxzrpuqxlomlnzzqokyrrmnsmsklnqt nxnxovtssozllllpnmmsoovsvnmtywpx
---
## Problem

A missing discovery ref gave KeyError. Explicit epic A followed by automatic allocation passed dry run then collided.

## Boundary

Plan parsing and ID allocation only. Preserve the ordinary ID modes and orphan adoption.

## Done when

Unknown @origin returns exit 2 with line and no traceback. Explicit and automatic IDs in both orders produce distinct IDs or the same pre-write refusal in preview and apply. Test counter, letters and time modes.

See docs/plans/python-review-7242.md. Use separate failing and passing changes for behavior. Record the observed result alongside the change IDs. File unrelated discoveries separately.
