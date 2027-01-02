## Context

A user typing “double that” after a handwritten question expects Buddy to remember its answer. The new turn has no source image of its own.

## Decisions

- Carry the original committed submission through the matching clear event. Recheck selected storage and preferences at the provider boundary and before saving.
- Reuse the Reader follow-up prompt and the prior turns from the selected conversation. Resolve the latest eligible capture of the bound source page independently of the six recent turns. Keep reviewed Writer commands on their own path.
- Bind a new assistant turn to that submission. Keep the image requirements for handwritten questions intact.
- Use the existing page heading, newest-first layout and verified save. Preserve earlier text and ink.

## Risks

A selection or page may change while the model runs. A stale selection cannot authorize another document. If display cannot be confirmed, retain the response and leave its delivery unconfirmed. A saved answer does not prove a hardware keyboard event.
