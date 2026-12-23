id: 046qvnp6d
kind: issue
title: pr union --declare: one ledger commit for a union's evidence, link moves and carrier open
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-23T14:51:09Z
---
Asked by macos-foundlings. A 26-PR union costs about 45 ledger writes (15 to 30 s each) before the gate can start. Exists today: evidence --manifest (one commit) and pr link --manifest (one write section), so the floor is about 3 writes. Wish: qew pr union ... --members N[@sha] ... [--remains ID] reads member declarations, moves closes/remains to the carrier, sets members related, records evidence (change ids unique to each member) and opens the carrier in ONE commit; refuses by name on a head mismatch or two members closing one item. Needs: a shared write section over evidence+link+open (pr_union plus replication.section), head check against the member's record, duplicate-close detection, RED/GREEN walks, three-place docs.
