## 1. Require a consistent original pair

- [ ] 1.1 Reject mixed startup order, repeated invocations and missing, invalid or nonzero restart counts for either original service. Cover the isolated failure and healthy order in regression tests.
- [ ] 1.2 Guard Reader snapshot and release preparation with the same pair and broker across input and rendering. Preserve timeout behavior and fixed reports.
- [ ] 1.3 Verify the real RM1 with the stock services running. Check service inspection, handoff, idle refusal and local saved-page preparation without generating input or requesting a model.

## 2. Deliver

- [ ] 2.1 Review the implementation, document the limits and validate, sync and archive the specification.
