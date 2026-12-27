## Why

A healthy process pair can still have a destructive response to failure. On the measured RM1 the editor has an independent failure handler which requests a reboot. A successful identity check must keep that risk visible to the operator.

## What Changes

- Inspect the two already loaded units for completion dependencies and direct power actions in the existing development observations.
- Surface a fixed restart block for the measured hazard without loading the handler or running any job.
- Exercise the independent recovery sequence against isolated observations, including actor loss and interrupted start claims.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `platform-runtime` separates healthy original service observations from recovery planning on the first-generation device.

## Impact

Only opt-in RM1 diagnostics and their fixtures change. No installed service, reboot action, vendor override or deployment is introduced.
