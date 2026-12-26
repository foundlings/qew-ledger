id: 046vt9ee6
kind: issue
title: Refuse uncertain plan adoption before creating a duplicate
parent: 
needs: 
labels: 
fields: {"plan":"python-review-7242","scope":"finishable","step":"R2"}
owner: 
priority: 1
created: 2026-12-26T01:35:28Z
discovered_from: 046vsxic4
evidence: wnszkpprynyqwuvyvmwqmkozuopxwvru lvuytsvkpwswmnsoskoswrquwtrlqwlo
---
## Problem

A truncated first event made the same create `--key` allocate another ID.

## Boundary

Read the first event in plan_apply on existing flat and sharded layouts. Do not redesign ID generation.

## Done when

On schemas 7 and 9 truncate the keyed first event. Identical retry and dry run fail with its path and no writes. A valid orphan is adopted and a clean retry changes nothing.

See docs/plans/python-review-7242.md. Use separate failing and passing changes for behavior. Record the observed result alongside the change IDs. File unrelated discoveries separately.
