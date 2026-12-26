id: 046vto9e1
kind: issue
title: Release an unmirrored provisional claim while offline
parent: 
needs: 
labels: 
fields: {"scope":"finishable"}
owner: 
priority: 2
created: 2026-12-26T01:43:34Z
discovered_from: 046vsxic4
evidence: qoqolsoquzoznxytotwytpqzxssnoqnn vkvqukkuommwruqnlpkrpsstnpyylrqy
---
## Where

Only the current holder of a never-posted, unsettled provisional claim with a configured primary and no mirror. Exclude confirmed claims, uncertain writes and other owners.

## Problem

After start --offline on a new item, release refuses because there is no primary issue. The agent cannot give up the local claim without publishing the item.

## Done when

In a command walk with a local fake primary, start offline, release with a reason, and retry. Observe zero primary requests, one release event and no owner. Sync afterwards must not revive the claim. Confirm that confirmed claims still require a primary release and that another actor cannot release without force.
