id: 046vt9feu
kind: issue
title: Measure overlap for independent targeted issue reads
parent: 
needs: 046vt9e6q
labels: 
fields: {"plan":"python-review-7242","scope":"finishable","step":"R11"}
owner: 
priority: 3
created: 2026-12-26T01:35:28Z
discovered_from: 046vsxic4
evidence: mqxmyuyxuytmttxkrsvlzplurpnoolzk xnnrmzornxvpqkvqqvynrqnrxyvtlyxk
---
## Problem

pull_items serializes independent HTTP reads. A fresh pool could make rate limits or partial failures worse.

## Boundary

One controlled experiment with local HTTP fixtures, concurrency 1 and 4. No default change or parallel ledger writes.

## Done when

Record five paired timings for 1 and 32 issues plus calls, peak overlap, event order, 404, 503 and rate-stop outcomes. Report adopt or reject against the thresholds in the review. A negative result finishes the experiment.

See docs/plans/python-review-7242.md. Use separate failing and passing changes for behavior. Record the observed result alongside the change IDs. File unrelated discoveries separately.
