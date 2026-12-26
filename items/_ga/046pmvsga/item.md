id: 046pmvsga
kind: issue
title: check and push refuse on races with concurrent writers: re-look at each reported problem (or read one commit's tree) before failing
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-22T23:57:32Z
evidence: rrspswvvrpmz xtonwwrnnqot rzuxklpptnro
---
From macos-foundlings: qew check ran 30+ min and reported 11 problems, 6 only races with writers (events/ID belongs to no item; synced_event newer than the item's newest event; pr links an item that exists). qew push refused after 586 s ('the ledger has 3 problem(s)') though the ledger was sound; push cost 586 s real, 51 s user, 14 s sys, 717 MB. Fix: look at a reported problem again before refusing (as reads do with LOOK_AGAIN), or read one commit's tree.
