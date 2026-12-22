id: 046p12nbs
kind: issue
title: Several pr link or evidence changes cannot be written in one commit
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-22T16:52:47Z
evidence: nwpypmpm kspxotom
---
## Where

src/qew/cmd_pr_link.py, cmd_evidence

## Problem

A merge gate that links eight PRs runs eight qew pr link calls, each a lock, commit and push (macos-foundlings 2026-12-22).

## Fix

pr link accepts several --related/--closes/--remains in one call (and several PR numbers), evidence accepts several items, each as one commit.

## Done when

one call links N declarations and leaves one ledger commit
