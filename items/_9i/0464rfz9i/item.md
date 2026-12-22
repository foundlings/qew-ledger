id: 0464rfz9i
kind: issue
title: A merged PR's remains declaration blocks a later PR's closes for the same item
parent: 
needs: 
labels: 
owner: 
priority: 1
created: 2026-12-13T03:19:19Z
evidence: upvxlmrt xsttqmsn
---
## Where

qew pr merge ledger preflight (closes/remains overlap check)

## Problem

foundlings #9867 is merged but still declares remains 045q8ezga; #10385 declares closes 045q8ezga, and qew pr merge 10385 --check --ledger-only refuses because it treats the merged #9867 as an unfinished slice. A merged PR's remains is history, not an open claim.

## Fix

Exclude merged (and closed) PRs from the closes/remains overlap check, or drop a PR's remains links when it lands.

## Done when

A test shows a merged PR declaring remains X does not block an open PR declaring closes X; two open PRs both closing X still refuse.
