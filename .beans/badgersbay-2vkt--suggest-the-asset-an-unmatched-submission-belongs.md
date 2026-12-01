---
# badgersbay-2vkt
title: Suggest the asset an unmatched submission belongs to
status: todo
type: feature
tags:
    - dashboard
created_at: 2026-10-06T13:56:20Z
updated_at: 2026-10-06T13:56:20Z
parent: badgersbay-6k0p
blocked_by:
    - badgersbay-uu74
---

In the unmatched block of the round view, a `serial_not_in_register` record
whose serial now resolves in the register gets a proposal beside its reason:

```
doornappel-pim · <serial> · 2026-09-29T15:11   serial_not_in_register
  → now in the register as TARI-00047 (owner, linux)
    [ re-attribute ]  reason: ________  name: ________
```

The suggestion is computed per request from `register.lookup(serial,
submitted_at)`, so it appears as soon as the register is deployed. No
suggestion when the serial still resolves to nothing, or when the round is
closed - in that case say why the button is absent rather than just omitting it.

## Tasks

- [ ] Compute the suggestion for each unmatched record in the round
- [ ] Render the proposal and the confirmation form (reason required)
- [ ] Closed round: show the suggestion as information, no form, with the reason
- [ ] Tests: suggestion present after the serial is added, absent for
      `no_serial`, absent for an unknown serial, no form in a closed round
