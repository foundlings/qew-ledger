id: 045nxv8b6
kind: issue
title: pr union and pr merge cannot merge a union of heads without rewriting the lead PR's branch
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-04T19:02:13Z
---
## Where

qew pr union / qew pr merge (multi-PR merge)

## Problem

qew pr union pushes the union onto the lead PR's own branch, and qew pr merge requires one head that contains all the others. A union therefore overwrites or sideways-moves the lead PR's branch (history rewrite on a pushed change), forces a rebuild whenever any member head moves, and has already caused overwrite accidents on lead branches. Wanted: build the union on a throwaway bookmark (union-<id>) and merge a set of PR heads through it while recording each PR's own head and declared items, leaving the lead branch untouched and detecting a moved member head before the gate starts.

## Done when

qew pr union --bookmark union-X pushes only that bookmark; qew pr merge N M ... accepts the union head from the bookmark, checks every listed PR head is an ancestor, merges and lands each PR with its own change ids as evidence, and leaves every PR branch unmodified.
