id: 046prccbc
kind: issue
title: Write path: coalesce the ledger push and skip the pre-write fetch when recent (owner decision: a write returns before the remote has it)
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-23T01:28:52Z
evidence: ootrxvlqspkq onpvkwoymoow
---
From macos-foundlings (trace of one qew comment, 22.5 s wall, 1.15 s CPU): remote.lock wait before fetch 3.7 s, jj git fetch 2.8 s, jj commit of one event file 4.3 s (snapshot of 65,000 files), remote.lock wait before push 6.1 s, jj git push 4.2 s. Ten agents write in turn so the lock is always held. Proposal: the write returns after the local commit; one push carries every committed change (a running or recent push is only marked 'more to do'); the fetch before a write is skipped when the last one is under 60 s. Open design points: durability (the command succeeds before the remote has it; a failed push is shown on the next command and in status), claims (the first push to land decides, so start/claim must still push), and who pushes if the writer exits. Needs an owner decision before building. Cheaper first lever: watchman for the jj snapshot (qew doctor --fix).
