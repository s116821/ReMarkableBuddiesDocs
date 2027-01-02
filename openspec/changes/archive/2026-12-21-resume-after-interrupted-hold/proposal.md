## Why

A keypress at the instant a finger lifts can turn a rejected gesture into a service failure. A subsequent deliberate hold should work without restarting Buddy.

## What Changes

Separate a canceled release from an input failure during the handoff to Reader or Blank Start.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `tablet-io` keeps the resident listener available after conflicting input.

## Impact

Both local and shared readers use the [same input guard](https://github.com/s116821/ReMarkableBuddies/blob/38f91b01/src/device/request_input.rs). No changes to gesture timing, document operations or model calls.
