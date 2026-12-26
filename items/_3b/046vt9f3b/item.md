id: 046vt9f3b
kind: issue
title: Compute plan readiness once across open epics
parent: 
needs: 
labels: 
fields: {"plan":"python-review-7242","scope":"finishable","step":"R9"}
owner: 
priority: 2
created: 2026-12-26T01:35:28Z
discovered_from: 046vsxic4
evidence: qqpqttppqvllxzktnkomkqvtyupmunrz qnvsqtrttppqrklltnostyxkmxlwqltx
---
## Problem

50 epics with one child each caused 5000 eligibility checks.

## Boundary

cmd_plan status and common readiness data only. Preserve ordering semantics and loud failures.

## Done when

At 50 epics and 50 children use at most 100 eligibility calls and one children map in status. Golden counts and tie order match. Dangling needs still fail before output.

See docs/plans/python-review-7242.md. Use separate failing and passing changes for behavior. Record the observed result alongside the change IDs. File unrelated discoveries separately.
