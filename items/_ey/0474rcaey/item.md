id: 0474rcaey
kind: issue
title: A command to list and remove mirror and baseline files that belong to no item
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-30T12:07:35Z
evidence: xpsvonokoonn ltmrrmnslxny pmxtpkrlnunu
---
Requested by macos-foundlings: mirror and baseline files can outlive their item (seen for 04735wkg8, 0472oycct, 0472oye91 after a sync dropped an imported twin). Nobody edits the ledger by hand, so qew needs a command: list the mirrors and baselines that belong to no item (read only), then remove them with a reason kept in the ledger. Follow the `qew repair-landings [--dry-run]` shape. Never touch a mirror whose item exists.
