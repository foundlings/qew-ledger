id: 046vt9ekp
kind: issue
title: Check the epic’s own blockers before automatic completion
parent: 
needs: 
labels: 
fields: {"plan":"python-review-7242","scope":"finishable","step":"R3"}
owner: 
priority: 1
created: 2026-12-26T01:35:28Z
discovered_from: 046vsxic4
evidence: xunvvknroromqpvtzuyzkttysulzqmlk mlwntyuqmymmvwqqpmvpxmmypqxomquo
---
## Problem

Finishing the only child completed an epic that still had an unmet need. Show and plan status then disagreed.

## Boundary

Share one epic decision across completion and advice. Preserve intentional explicit claims, distinguish closed from delivered.

## Done when

Unmet or gated parents stay open after child finish. A normal eligible cascade finishes once. Show and plan status agree for draft, held, closed-only, already finished and mixed children. Retest pinned hints.

See docs/plans/python-review-7242.md. Use separate failing and passing changes for behavior. Record the observed result alongside the change IDs. File unrelated discoveries separately.
