## Why

A person submitting a handwritten question stays on the source page while Buddy interprets and answers it. On the tested reMarkable 2, another 16.6 seconds elapsed between the last model reply and the page insertion acknowledgement. The gesture should open the conversation promptly even when the model is slow.

## What Changes

- Avoid reading the whole Local conversation twice to show the heading, a handwritten question or an answer below it. Check the two ownership records during setup and verify the complete history before input.
- Reuse the full inspection from page creation for the first Local heading when the conversation contains only opening records and the store has stayed unchanged.
- Resolve each original conversation transaction from its own committed record references. Opening a page should not search all stored revisions once per transaction member.
- Reuse the current conversation's record index to check the page binding and saved exchanges. Avoid copying the captured history again when preparing a reply.
- Enter the fixed heading on an eligible blank Local or Shared conversation page in one guarded keyboard operation before handwriting recognition.
- Avoid duplicate page reads while preparing a handwritten question above earlier exchanges on a Local conversation page.
- Accept handwritten questions on registered portrait notebook paper in the installed native editor. Retain that paper when the editor copies it onto the new conversation page.
- Read the source identity and capture its pixels as one closed pair on the retained installed native connection.
- Use the final check of a successful native insertion to start the immediate selection read on that same connection. Still verify the selected page before writing.
- Check installed files together during each live progress check so files in the same directory share the walk from the root.
- Remove duplicate input polls during live page reads when no work occurs between them.
- Check the session before reconnecting the conversation editor only when a reconnect is needed. Keep the checks around broker access, edits and reply delivery.
- Capture the submitted page and open its conversation immediately. Reopen the associated adjacent Buddy page, or insert one when the conversation has no page yet.
- Use the captured source for routing, recognition and answering. A model reply, generated text size, optional indicator or fixed delay cannot be a prerequisite for opening the conversation.
- Avoid repeating a full history inspection for an already bound Local conversation when matching a confirmed insertion or when a pre-swipe check confirms the entire Store index is unchanged.
- Resume the first write on an already bound, verified blank Shared conversation after an ordinary handwritten request stops before producing any text or turn, if this is the most recent unstarted Shared opening for that owner in the same service run.
- Submit the permanent `ReMarkableBuddies` heading once as soon as the Local or Shared conversation opens on a verified writable blank page. Prepare and dispatch recognition without waiting for the heading to save. In the separate RM2 3.29 stock notebook package, attempt the heading on a verified fresh insertion or an eligible previously bound blank page before source image preparation, context capture or model submission.
- Present an unsuccessful request as a short Buddy reply in the conversation the user opened. Preserve the source and keep diagnostic details in the log.

- Show one existing request-failure notice when Shared Reader cannot use a recognition response on the writable conversation it opened.

## Capabilities

### Modified Capabilities

- `historical-conversation-ledger` covers finding a page without searching saved conversations when either required record is absent.
- `tablet-io` covers event-driven idle waiting and ownership checks around ordinary page reads, the immediate installed source pair and the conversation editor.
- `reader-answer-pages` covers when an ordinary handwritten submission opens a shared Reader/Writer conversation.
- `sanitized-conversation-feedback` covers what the user sees if a request fails after the page opens.

## Impact

Affects the installed tablet app's ordinary source submission, conversation page placement, and display of request outcomes. Uses the existing source capture, page association, insertion and navigation operations, and error catalog. The acceptance case uses the normal packaged service and separately times page opening and model work.
