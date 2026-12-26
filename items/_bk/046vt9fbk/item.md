id: 046vt9fbk
kind: issue
title: Limit scoped push mirror reads to the affected items
parent: 
needs: 
labels: 
fields: {"plan":"python-review-7242","scope":"finishable","step":"R10"}
owner: 
priority: 2
created: 2026-12-26T01:35:28Z
discovered_from: 046vsxic4
evidence: ksxzpmpyyzsrznlwwylrqzpvmoryklzq klqywkwoxkwokozpvswrvxlvloxtynzt
---
## Problem

One selected item out of 100 caused sync_target to load mirrors for all 100.

## Boundary

Push selection and number lookup after the structural check. Keep dependencies, parents, stale links, aliases and selection rules.

## Done when

A one-item push among 100 independent items loads no unrelated mirrors inside sync_target. Compare the resulting links and cards to full sync on a second graph with a removed need, parent and dependent.

See docs/plans/python-review-7242.md. Use separate failing and passing changes for behavior. Record the observed result alongside the change IDs. File unrelated discoveries separately.
