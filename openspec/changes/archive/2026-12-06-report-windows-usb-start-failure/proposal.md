## Why

Windows can enumerate the tablet’s USB adapter even when its driver cannot start. Manager currently tells the user to check the cable and tablet trust in that case.

## What Changes

- Identify Windows Device Manager Code 10 on the configured USB device when a wired tablet read fails.
- Show the specific diagnosis in the existing Tablet view in browser and desktop Manager.

## Capabilities

### Modified Capabilities

- `manager-wired-observation`

## Impact

The Windows observer and shared connection view gain one failure result.
