---
# badgersbay-rxe8
title: Show that a scan was re-attributed
status: todo
type: feature
tags:
    - dashboard
created_at: 2026-10-06T13:56:20Z
updated_at: 2026-10-06T13:56:20Z
parent: badgersbay-6k0p
blocked_by:
    - badgersbay-ogbx
---

A re-attributed scan must not look like one that matched at arrival. An auditor
reading the round view should see, on the asset's row, that the evidence was
attributed afterwards: by whom (self-reported), when, and why - with a link to
the re-attribution record next to the evidence badges.

## Tasks

- [ ] Marker on the scanned row with reattributed_at, reattributed_by, reason
- [ ] The re-attribution record downloadable beside the evidence
- [ ] Round filter/search keep working on re-attributed rows
- [ ] Withdraw button on the marker while the round is open
- [ ] Tests for the marker and the download
