## Why

The supervised shared Reader accepts a handwritten question but only waits for another gesture after saving its answer. Its installed editor never receives the next typed question. A user should be able to ask “double that” on the same page.

## What Changes

- Connect the installed shared Reader to the existing opt-in editor after a confirmed answer on a bound page.
- Carry the selected conversation and original source through an explicit typed Reader submission, the matching clear and the saved reply.
- Preserve the separate stock-reader, local and Writer paths.

## Capabilities

### Modified Capabilities

- `conversation-context` — accept a live follow-up in a shared conversation on the installed editor route.

## Impact

Changes Buddy's supervised shared Reader and its saved-page checks. No new setting or shortcut, editor protocol, storage namespace or sync transport.
