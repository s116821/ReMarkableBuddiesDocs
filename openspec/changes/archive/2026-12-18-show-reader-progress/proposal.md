## Why

The same heading appears while Reader is composing an answer and when the conversation is idle. Users need a visible indication during that wait without accumulating temporary text in their notebooks.

## What Changes

- On supported installed Reader pages, show Working… beside the heading after presenting the interpreted question.
- Retire the indication when the answer is ready, the user leaves or the active request ends.
- Keep question handling, saved turns and failure messages independent of this optional indication.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `reader-progress` covers transient feedback on a verified conversation page.

## Impact

Reader uses the supervised Qt editor's optional pending label on the installed RM2 path. The source page, standalone paths and active keyboard mapping stay unchanged.
