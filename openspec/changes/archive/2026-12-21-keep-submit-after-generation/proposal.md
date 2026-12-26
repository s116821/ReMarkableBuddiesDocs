## Why

The shared Reader stops polling the editor when generation finishes. A follow-up submitted while the answer is being stored can remain on the page as an unsent draft.

## What Changes

Check the original listener once when answer publication returns. Preserve the earlier message and its generated reply when the next Submit is already waiting.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `conversation-context` covers an explicit Submit queued during publication.

## Impact

The [shared typed Reader](https://github.com/s116821/ReMarkableBuddies/blob/831089d1/src/workflow/orchestrator/stock_reader/selected/typed/reply.rs) owns this transition. Ordinary idle Submit, Writer Save and interrupted model requests keep their existing rules.
