id: 046vt9fmg
kind: issue
title: Reject failed commands in compact read measurements
parent: 
needs: 
labels: 
fields: {"plan":"python-review-7242","scope":"finishable","step":"R12"}
owner: 
priority: 2
created: 2026-12-26T01:35:28Z
discovered_from: 046vsxic4
evidence: vsssynzrnxkxrrwuzwkkrxpnvkqppzut lqkwmnysrkzxolntzkzzyzvqwyyxpzku
---
## Problem

measure_reads treats a failed command with empty stdout as zero bytes and can reward it.

## Boundary

Existing read-size script and walk only. Do not raise size budgets.

## Done when

Inject one failed read and a failed fixture start. Both `--check` and `--record` fail before replacing the reference file. Successful fixture still passes and reports four nonempty valid answers.

See docs/plans/python-review-7242.md. Use separate failing and passing changes for behavior. Record the observed result alongside the change IDs. File unrelated discoveries separately.
