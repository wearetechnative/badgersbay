---
# badgersbay-uu74
title: 'Re-attribute through the dashboard: the write path and its guards'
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

`POST /reattribute` writes the record from the overlay story, after checking
everything that would make it wrong. Same shape as `do_POST_exception`:
dashboard password, a required reason, `marked_by` self-reported and shown as
such.

## Guards

- The record exists and is in `unmatched/`
- `unmatched_reason` is `serial_not_in_register`
- Its round is open (decision 1); a closed round refuses with a message saying
  so, not a silent no-op
- The chosen asset is the one `register.lookup(serial, submitted_at)` resolves
  to - the operator confirms the match, it does not pick freely
- Not already re-attributed
- Reason non-empty

Written through a `.tmp` file and `os.replace`, as
`repair_hardeningkitty_records()` does, so an interruption leaves nothing half
written. Cache rebuilt afterwards. Owned by the service user by construction,
which removes the root-ownership trap of the manual fix.

## Withdraw

A withdraw that removes the re-attribution, under the same open-round rule, in
case the wrong record was confirmed. Mirrors `ExceptionStore.withdraw()`.

## Tasks

- [ ] Handler and routing for re-attribute and withdraw
- [ ] Every guard above, each with its own refusal message
- [ ] Atomic write; cache rebuild
- [ ] Log line naming record, asset, period and who
- [ ] End-to-end tests: success, each refusal, withdraw, closed round refused
