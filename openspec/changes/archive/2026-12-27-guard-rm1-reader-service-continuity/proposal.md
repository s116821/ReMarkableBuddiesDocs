## Why

After an automatic editor restart, the original sync process can still own its broker name. Both services can appear active. Reader needs to reject this combination before preparing a saved-page request, even when it first observes the pair after the failure.

## What Changes

- Require distinct service invocations, measured editor-before-sync startup order and zero automatic restarts on both loaded RM1 services.
- Retain the same service and broker identities across Reader input and local request preparation.
- Keep the existing refusal on timeout and the explicit block on restart.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `platform-runtime` requires compatible service history for the first-generation Reader observation and original-pair checks.

## Impact

Only development observations on the measured RM1 profile change. No service control, persistent device change, model call or installed capability is added.
