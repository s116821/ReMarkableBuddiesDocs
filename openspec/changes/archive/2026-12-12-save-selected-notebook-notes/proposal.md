## Why

A handwritten request to save a note from a shared notebook currently stops before Writer. The user needs the configured destination to receive the note only after Buddy has admitted the exact save under the shared document's winning revision.

## What changes

- Route explicit selected stock current-page saves through the shared Writer receiver and existing note exporter.
- Put export admission and results in the existing selected document closure.
- Use the running shared Worker to acknowledge the original winning admission and keep any unresolved outcome visible through reopen.

## Affected capability

- `writer-export-flow`
