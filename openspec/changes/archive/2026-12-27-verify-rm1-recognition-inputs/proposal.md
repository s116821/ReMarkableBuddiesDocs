## Why

A successful saved-page render leaves a gap before recognition. The RM1 needs to demonstrate that the existing Reader and shared Reader/Writer request builders can consume the same ink on the tablet, without a model account or a document edit.

## What Changes

- Extend the development preflight through local preparation of the four stock image views.
- Exercise both initial prompt routes inside the existing input, source and editor guards.
- Discard all content and report only a fixed preparation result.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `platform-runtime` requires a local request preparation check for a successful RM1 preflight.

## Impact

The development check reuses Buddy's existing Blank page conversion and request assembly. Installed admission, prompts, model selection and device effects are unchanged.
