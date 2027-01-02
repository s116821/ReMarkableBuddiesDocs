## Why

The installed shared Reader listens again only after a confirmed answer. A second deliberate Submit during generation should update the request in the same conversation.

## What Changes

- Listen on the just-presented shared question during generation when the existing shortcut is enabled.
- Retain a matching Submit before clearing anything. Cancel and join the first request before sending the replacement.

## Capabilities

### Modified Capabilities

- `conversation-context` extends installed shared continuation to a live pending question.

## Impact

This affects the installed shared Reader, its selected conversation records and the optional editor subscription. The provider contract, clock limits, shortcuts and stored format are unchanged.
