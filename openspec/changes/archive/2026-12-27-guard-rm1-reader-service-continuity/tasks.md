## 1. Require a consistent original pair

- [x] 1.1 Reject mixed startup order, repeated invocations and missing, invalid or nonzero restart counts for either original service. Cover the isolated failure and healthy order in regression tests.
- [x] 1.2 Guard Reader snapshot and release preparation with the same pair and broker across input and rendering. Preserve timeout behavior and fixed reports.
- [x] 1.3 Verify the real RM1 with the stock services running. Check service inspection, handoff, idle refusal and local saved-page preparation without generating input or requesting a model.

## 2. Deliver

- [x] 2.1 Review the implementation, document the limits and validate, sync and archive the specification.

## Evidence and limits

An isolated systemd 259.5 guest kept the original sync and broker owner after a direct editor restart. Separate stand-ins exercised actor loss, failure before or after a start submission and a missing owner. They cannot qualify vendor recovery.

On RM1 3.29.1.0, the [reviewed development build](https://github.com/s116821/ReMarkableBuddies/commit/004e2629dff63f1b2d9a1f251095e0803100a28f) observed both running stock services and their restart block. A second process verified the same pair. A wrong digest, attempted overwrite and identical copy were rejected. The timed Reader command reached readiness and exited without a snapshot after three idle seconds. A separate snapshot prepared both routes and all four views. The original screen and fixture files matched afterward and temporary staging was removed. No physical release, stock restart, live model, foreground identity or installed operation was tested.
