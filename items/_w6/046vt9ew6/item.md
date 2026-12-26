id: 046vt9ew6
kind: issue
title: Order declared landings by prerequisites and children
parent: 
needs: 
labels: 
fields: {"plan":"python-review-7242","scope":"finishable","step":"R5"}
owner: 
priority: 1
created: 2026-12-26T01:35:28Z
discovered_from: 046vsxic4
evidence: nxvzlolnslysrkvzzxnlkrnskylwupuo kzlrvnzpxvlywpxtwqnnynzrpwpmzrvv
---
## Problem

Closing a dependency and its dependent can leave the latter pending solely due to ID order. Preflight also accepts a closed need.

## Boundary

Schema 9 ledger-only preflight and landing of the declared union. No branch rewrites or forge merge policy change.

## Done when

Both ID orders and a cross-PR need finish in one pass. A closed external need fails preflight. A cycle in required finish order gets a named refusal. Repeating land adds no duplicate completion.

See docs/plans/python-review-7242.md. Use separate failing and passing changes for behavior. Record the observed result alongside the change IDs. File unrelated discoveries separately.
