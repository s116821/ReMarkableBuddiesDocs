## Context

The selected editor has one request slot. The next explicit Submit can replace a typed request in progress. The slot must stay available for that event.

## Decisions

Use the SDK's combined wait with progress only when the typed question is already shown and the service arms its successor subscription. The idle listener remains a normal draft wait. Both paths use the same binding, opt-in shortcut and authenticated connection. The editor pin prevents offering a new command to an older binary.

Keep the existing completion and interruption paths. The next edit, Submit, connection close or loss of the selected page releases the temporary display. There is no status write to the notebook, receipt wait, timer or second request.

## Verification

Check the SDK listener with and without display space and the combined service in CI. Verify physical appearance and follow-up input separately on a matching installed build.
