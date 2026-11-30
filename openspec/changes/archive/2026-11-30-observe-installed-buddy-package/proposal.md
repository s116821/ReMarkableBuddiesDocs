## Why

A firmware change can leave a Buddy package registered locally while its service unit is missing. The Installed Buddy row needs to explain the package record and any declared firmware mismatch.

## What Changes

- Read the supported Vellum package record during the existing wired observation.
- Display the recorded Buddy version and explain a mismatch with an exact declared firmware dependency.
- Preserve independent service and binary reporting and the existing installation boundary.

## Capabilities

### Modified Capabilities

- `manager-wired-observation`: Report bounded local package metadata in the shared Manager UI.

## Impact

The shared wired observer, host observation validation and Angular Installed Buddy row change together.
