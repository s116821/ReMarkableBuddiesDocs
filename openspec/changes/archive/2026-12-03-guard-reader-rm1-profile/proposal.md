## Why

The real Reader can construct its legacy screen and input paths before its
input observer rejects the unqualified reMarkable 1. Block that construction
until the RM1 has its own evidence-backed native profile.

## What Changes

- Refuse the real Reader backend on an identified RM1 before opening input or
  selecting framebuffer capture.
- Keep passive display inspection, simulation and offline commands available
  through their existing entry points.

## Capabilities

### Modified Capabilities

- `reader-answer-pages`: refuse the real Reader backend on an RM1 that lacks a
  qualified capture and navigation profile.

## Impact

The guard belongs in ReMarkableBuddies. The SDK qualification change owns the
profile and physical validation needed to enable Reader on the RM1.
