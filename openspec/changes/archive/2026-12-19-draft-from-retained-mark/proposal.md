## Why

In an existing conversation, “make a note from just the circled part” can become a draft of the conversation transcript. The original marked selection already belongs to the question.

## What Changes

- Reuse that selection for an explicit typed request in a local conversation.
- Ask for a clear selection if the original cannot be identified. Keep ordinary conversation drafts and revisions on their existing paths.

## Capabilities

### Modified Capabilities

- `writer-drafts` covers the source of a new note requested from an earlier mark.

## Impact

This changes Buddy's typed routing and local draft preparation. It requires no new control, classifier call, stored schema or export action.
