# Save a circled note from a shared notebook

## Why

The shared stock Writer can draft from a circle and can send an explicit whole-page save. An explicit save of the circled part should send the corresponding regional draft through the same selected export flow.

## What changes

- Bind an explicit circled save to the captured page and verified footprint.
- Reuse the selected export journal, Worker acknowledgment, and configured destination.
- Keep draft-only requests local and preserve the draft when a save is unavailable or uncertain.

## Impact

The change extends the shared stock Writer and the `writer-export-flow` contract. Physical tablet and live account acceptance are tracked separately from the controlled application check.
