---
# badgersbay-ogbx
title: 'Read-time overlay: a re-attribution record changes how a submission is counted'
status: todo
type: feature
tags:
    - evidence
created_at: 2026-10-06T13:56:20Z
updated_at: 2026-10-06T13:56:20Z
parent: badgersbay-6k0p
---

The read side, built first so the write path has something to land in.

A file beside a submission - say `reattribution.json` in the record directory -
records that the submission belongs to an asset:

```json
{
  "asset_id": "TARI-00047",
  "audit_period": "2026-09",
  "reason": "serial added to the register after submitting",
  "reattributed_by": "self-reported name",
  "reattributed_at": "2026-10-06T13:07:44"
}
```

`_read_record()` applies it when present: `asset_id`, `owner` and `class` from
the register row, `unmatched_reason` cleared, `evidence_predates_owner`
recomputed from `submitted_at` and the row's `owner_since`. `audit_period` and
`timeliness` are not touched - they were computed at arrival independently of
the register and are already right. `submission.json` is never written.

The record keeps a marker that it was re-attributed (and the re-attribution
itself), so the round view can say so.

## Tasks

- [ ] Define the re-attribution record and its location
- [ ] Apply it in `_read_record()`; the original fields stay readable
- [ ] Ignore a re-attribution whose `audit_period` does not match the record's,
      or whose asset no longer resolves - log it, count the record as unmatched
- [ ] An overlaid record counts as scanned in `compute_round_state()` and leaves
      `cache.unmatched()`
- [ ] Tests: overlay applied, `submission.json` byte-identical afterwards,
      `evidence_predates_owner` both ways, stale re-attribution ignored
