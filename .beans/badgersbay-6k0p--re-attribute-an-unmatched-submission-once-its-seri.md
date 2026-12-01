---
# badgersbay-6k0p
title: Re-attribute an unmatched submission once its serial is in the register
status: todo
type: epic
tags:
    - dashboard
    - evidence
    - asset-register
created_at: 2026-10-06T13:56:19Z
updated_at: 2026-10-06T13:56:19Z
---

A submission whose serial is not yet in the register is filed under
`unmatched/` with `unmatched_reason: serial_not_in_register`. Adding the serial
to the register afterwards does nothing for it: attribution is resolved once, at
arrival, and written into the record (`store_submission()`), so the asset stays
**outstanding** in its round while its evidence sits in the unmatched block.

That is the right default - a closed round must keep reporting what was true
when it was scanned - but it leaves no way to say "this scan was TARI-00047's"
other than editing files on the host.

## How it surfaced

On 2026-10-06 TARI-00047 had submitted on 2026-09-29 (round 2026-09, on time)
before the register carried its serial. The only fix was manual, on
compute2-prod: move the record directory, `sed` five fields in
`submission.json`, `chown`, restart. It went wrong three ways before it went
right - copied instead of moved (listed twice as unmatched), moved without
editing the file (attribution is read from `asset_id`, not the directory), and
left owned by root (the next submission of that serial would fail to create its
directory). The procedure is documented in technative-awsaccounts-workloads,
`documentation/ec2_compute2/badgersbay-asset-register.md`; this epic replaces it.

This will recur: every asset that submits before the sheet is updated lands
here.

## Decisions

1. **Open rounds only.** A record can be re-attributed only while its round is
   open (`scan_start <= today <= coverage_end`, as `compute_round_state()`
   defines `is_open`). A closed round's figures do not move.
2. **A separate record.** The re-attribution is written beside the submission as
   its own file, the way an exception is. The original `submission.json` and the
   evidence are never rewritten; the correction can be pointed at on its own,
   with who, when and why.
3. **Automatic suggestion.** When an unmatched record's serial now resolves in
   the register (`register.lookup(serial, submitted_at)`), the dashboard proposes
   that asset. The operator confirms with a reason; nothing is attributed without
   that confirmation.

## Scope

Only `serial_not_in_register`. A `no_serial` record carries nothing to match on
and is out of scope - it stays a client problem.

## Worth deciding

**Move the directory or leave it in `unmatched/`.** With decision 2 the record
no longer needs to look as if it had been matched at arrival: the overlay can be
applied at read time wherever the record lives. Leaving it in place keeps the
evidence exactly where it was written, avoids the ownership trap entirely, and
keeps `/evidence/` links already filed in a compliance sheet working. Moving it
makes the tree tell the truth on its own, without the overlay. Recommendation:
leave it in place.

## Stories

- Read-time overlay: a re-attribution record changes how a submission is counted
- Re-attribute through the dashboard: the write path and its guards
- Suggest the asset an unmatched submission belongs to
- Show that a scan was re-attributed

## After release

Replace the manual procedure in the workloads documentation with a pointer to
the button.
