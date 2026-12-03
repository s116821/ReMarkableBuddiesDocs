## Why

Manager v0.42.2 told a user to set up their computer immediately before its browser successfully identified a physical reMarkable 1 over USB. The connected screen still asked the user to plug it in.

## What Changes

- Distinguish a host that has not read the tablet from one that cannot connect.
- Keep connection prompts and read-failure alerts tied to the actual result.

## Capabilities

### Modified Capabilities
- `manager-foundation` — initial and completed wired connection feedback.

## Impact

The shared Angular renderer and existing browser and Electron checks change. The host protocol, explicit Read action and installation controls keep their existing behavior.
