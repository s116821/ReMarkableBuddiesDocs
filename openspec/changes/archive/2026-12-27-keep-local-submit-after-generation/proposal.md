## Why

A typed Submit can reach the Local editor listener while Buddy saves the preceding answer. Retiring that listener before checking its queue can miss the new message.

## What Changes

- Check the existing listener after the answer is saved and before page output.
- Keep the generated answer in the conversation with delivery unconfirmed when a new Submit replaces its page write.

## Capabilities

### Modified Capabilities

- `conversation-context` covers a queued Submit during Local typed Reader answer publication.

## Impact

Installed Local typed Reader and its existing draft listener.
