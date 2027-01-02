## Why

During an RM2 trial, repeated presses in the configured corner interrupted an accepted Reader request before its conversation page opened. Repeating the trigger should leave the accepted request running.

## What Changes

- Widen the selected corner from 68 to 88 virtual units per side. A finger settling near the previous boundary could cancel a deliberate hold on the RM2.
- Keep processing the accepted Reader request through short or held single-finger presses that start and stay in its configured trigger corner.
- Consume those presses as part of the active request. A contact held across completion cannot become the next hold. A separate hold after full release can start another request.
- Retain the existing two-second Reader hold and full release, along with interruption, owned input, and input integrity checks.

## Capabilities

### New Capabilities

### Modified Capabilities

- `tablet-io` specifies which repeated corner contacts the installed Reader ignores while a released request is active.

## Impact

The installed Buddy input guard and its handoff to idle recognition. Covers the REM-63 tablet path and REM-40 interruption behavior.
