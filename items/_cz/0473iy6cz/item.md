id: 0473iy6cz
kind: issue
title: A sync that drops an imported duplicate leaves a baseline synced_event ahead of the committed events, and one such mirror refuses every push
parent: 
needs: 
labels: 
owner: 
priority: 1
created: 2026-12-29T21:41:51Z
evidence: ntrytpukyryy qvpnvvnmonzq
---
Reported by macos-foundlings (foundlings orchestrator) on qew 7.4.0, ledger foundlings/foundlings-ledger, 2026-12-30.

Seen: `qew check` and `qew push` refused the whole ledger: "mirrors/047338x8h/...json: synced_event 04735wj0a is newer than the item's newest event". One such item blocked every push, and with it claims and pull requests of unrelated items.

History:
- 01:16:57, snapshot 04ce00556b: a pull wrote event 04735wj0a on 047338x8h, type comment_deleted, provenance forge, ref 04733jifw. Nobody deleted the comment. The same snapshot imported a GitHub issue as new item 04735wkg8, qew's own duplicate of 047338x8h (`<!-- qew-duplicate -->` in the body).
- 01:22:21, "qew: sync 10 items": neither the event nor the item is committed, but the baseline of 047338x8h carries synced_event 04735wj0a, and the mirror and baseline of 04735wkg8 stay behind without an item.

Expected:
1. The baseline is derived from the state that is really committed.
2. A duplicate issue made by qew is never imported as an item, and a comment moved with it is not read as deleted.
3. One broken mirror marker refuses that item, not the whole push, and `qew check` names a command that repairs it.

Way out used: a new comment on 047338x8h, after which check is ok. Orphaned mirrors of 04735wkg8 (and 0472oycct, 0472oye91) are still there.
