## Why

Typing on the blank line below a shared Reader answer's title changes the saved file. After the user leaves and returns, Buddy can mistake that draft for an edit to the previous answer and stop listening.

## What Changes

- Resume typing after a draft-only save on a shared Reader page, including after restarting Buddy in the same editor session.
- Keep the saved answer, ink and formatting intact. Only explicit Submit can send the draft.

## Capabilities

### Modified Capabilities

- `conversation-context` — recognize the input line separately from the rest of the saved shared page.

## Impact

The installed service uses the existing editor, shared storage and local cache. The notebook remains the only place that stores unsent text. No change to sync, backups, shortcuts or provider calls.
