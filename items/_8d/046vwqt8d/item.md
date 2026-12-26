id: 046vwqt8d
kind: issue
title: Decouple ledger construction from item commands
parent: 
needs: 
labels: 
fields: {"scope":"finishable"}
owner: 
priority: 2
created: 2026-12-26T02:46:18Z
discovered_from: 046vsxic4
evidence: wnpurxnouomltrlrnmuoxsruwvuoyqzo kmmkmrkxmtvynkmllzplwqqorrytwovy
---
## Where

Callers of ledger_for and the plan input cycle. No new packages or public CLI changes.

## Problem

Importing item commands for access to the ledger couples 41 modules to the item implementation.

## Done when

All ledger_for callers take the factory beside open_ledger. cmd_items and plan_apply no longer import each other. Existing startup, replication and CLI walks still pass including auto_commit false.
