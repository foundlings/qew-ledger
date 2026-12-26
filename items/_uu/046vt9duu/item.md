id: 046vt9duu
kind: task
title: Require the same checks at epic completion and PR landing
parent: 046vt9dbg
needs: 046vt9dsh 046vt9ekp 046vt9ew6
labels: 
fields: {"plan":"agent-acceptance","scope":"finishable","step":"A5"}
owner: 
priority: 2
created: 2026-12-26T01:35:28Z
evidence: rrkpqknkrnumxumyzkrwulqqxtynmrxx ukqmnuoqztkksrplnqpowptpkwkqkpmx xlnuqrtstynnnrmttrrrtspuqupzxklw qrsuuwnnzppzzvurslmwsuosptulrlnq
---
## Problem

An automatic finish can skip a parent condition or partial PR role.

## Boundary

Wire the existing completion decision to the automatic paths. No change to forge merge strategy.

## Done when

Exercise Phase 5 with an unclaimed goal, finite epic, mixed children and schema 9 closes/remains/related. Only verified deliveries finish. A missed result after merge stays pending, retry records one completion.

See docs/plans/agent-acceptance.md. Use separate failing and passing changes for behavior. Record the observed result alongside the change IDs. File unrelated discoveries separately.
