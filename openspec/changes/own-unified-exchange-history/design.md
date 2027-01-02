## Existing host boundary

The [host design](../archive/2026-11-06-own-host-exchange-history/design.md) defines which exchange can change. The installed app uses the same controller and a local presentation receipt. The ledger remains the only conversation store.

## Installed editor integration

Only a newly confirmed local answer can supply the reversible unit. Keep the
receipt in memory and never reconstruct it from a saved draft, a backup or a
reopened notebook. Use the same exchange controller for an ordinary four-finger
Undo or two-finger Redo. Preserve the rest of the page and retain the ledger as
the conversation record. Neither gesture routes a new request.

The SDK checks the exact selected field against a complete prefix, owned span
and suffix. Removal and insertion are inverse operations. Correlate the live
reply to the journaled operation, then consume the notebook's save notification
and verify the original page, remaining text, formatting and ink. A later edit
or uncertain result consumes the live grant. Never retry a removal on reopen.

When the answer and the next draft share one save, the saved file includes
both, while the transcript excludes the draft. Verify the original file
digest and the entire transcript before treating the intervening text as
the composer. Match the full prefix in the editor. Keep the unsent draft on
the page through both gestures and outside the transcript used for Submit.

## Interrupted saves

Before sending an edit, keep the original file digest and a fingerprint of
the page without the owned exchange in the same local journal entry. The
fingerprint covers the binding, conversation revision, formatting and ink.
Record the editor reply and the file observed on disk separately.

Include the composer in that fingerprint. For a nonempty draft, retain
the original request digest for reply matching and mark the stored span
as omitting the draft. Only the live command needs the full prefix.
On return, verify the whole shorter page including the draft before
refreshing the transcript boundary. Never persist a copy of unsent text
in the history journal.

Existing records keep their exact wire bytes. Only the first edit with a
nonempty composer requires journal format 4. Builds limited to formats 1–3
cannot read that journal. Preserve it across rollback and use a compatible
build to settle pending edits.

On return, compare the exact page and all surrounding content. If the
requested result is present, refresh the draft boundary and retire only that
reservation. The unchanged original file is conclusive only once the editor
process that could still save it has been replaced. A different file, binding
or conversation revision leaves the edit unresolved. This check sends no
editor command and cannot restore permission to Undo or Redo.

## Fresh answers in Shared mode

Use the same native range edit and journal for both storage modes. Only the
live save of a handwritten or typed answer in the current visit can grant
history. A Submit boundary, failure notice, draft, imported answer or later
visit cannot grant it. Preserve the original completion separately from the
latest visible scene, so the next Submit can still identify the answer.

Check the selected document and the completed turn in addition to the root
and binding. Completion can change the answer without advancing the root.
Use the existing Shared publication guards across the native operation.
If the winner changes first, drop the gesture. If the edit starts first,
confirm the independent save before releasing it or leave an uncertain
operation for read-only reconciliation. Keep the action local to the
display. It never deletes a conversation, edits exported notes or replays
an earlier tablet's gesture.

## Remaining verification

On an RM2, verify a first reply and a typed follow-up. Undo twice and confirm
only the newest exchange disappears. Redo twice and confirm it returns once.
Check the saved text, paragraph breaks, older ink, draft and focus. Repeat
after editing text, leaving the page, restarting the service and restoring a
backup. None of those actions grants authority over an earlier exchange.

Check a disconnect during the edit and after acknowledgement but before save.
The local journal must distinguish both cases and support read-only settlement
without retrying the edit. Record actual time to save. No history action
should invoke the model, change the source page or affect an exported note.
