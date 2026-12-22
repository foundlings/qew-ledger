id: 046ow8q1u
kind: issue
title: A jj operation split (sibling of the working copy's operation) exits every ledger command 3 until repaired by hand
parent: 
needs: 
labels: 
owner: 
priority: 1
created: 2026-12-22T15:14:15Z
discovered_from: 046es3x38
evidence: tquroxzw vorylmpl
---
## Where

src/qew/ledger_repo.py (run, sync path); foundlings-ledger

## Problem

From 22:54 to 23:14 on 2026-12-21 every qew command on foundlings-ledger, even status, exited 3: 'The repo was loaded at operation 5f840e846518, which seems to be a sibling of the working copy's operation 85cda38ea11a'. Both operations were 'bookmark set main -r @-' to the same commit during 'qew: sync 046ov5723'; a status (export git refs) ran in between: a step that ran twice, or two commands on the ledger at once. Repaired by hand with 'jj --ignore-working-copy op integrate 85cda38ea11a'; no content changed.

## Fix

Prevent the split (find the double or concurrent bookmark set in sync), or detect it in LedgerRepo.run, integrate by itself when both sides set the same bookmark target, and otherwise name the repair command. Regression walk for the split state.

## Done when

a walk builds the sibling-operation state and a command either integrates it or names 'jj op integrate'; a sync run twice leaves no split
