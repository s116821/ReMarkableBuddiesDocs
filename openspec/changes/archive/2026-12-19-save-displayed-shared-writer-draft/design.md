## Context

The existing [selected Save](https://github.com/s116821/ReMarkableBuddies/pull/524) uses stock evidence. The [installed shared Reader](https://github.com/s116821/ReMarkableBuddies/pull/599) has a separate editor visit and draft acknowledgement.

## Decisions

- Arm the existing optional editor from the confirmed, complete current-page draft. Keep the exact page, conversation, revision and displayed draft together. A compact notice cannot establish a reviewed draft.
- Check the live edit and selected records before retaining an explicit Save. Clear only that retained edit. Require the unchanged draft after clearing and use the existing export owner with its original correlation, Worker acknowledgment and reconciliation rules.
- As with stock Save, confirmation of the cleared page commits the request to that draft. Later navigation can suppress the status without changing the request. Report the actual outcome above the draft when the page remains available. A failed page update cannot replay a write. Allow a later Reader follow-up in that same conversation with the original source.
- Keep Reader interruptions and Writer saves separate. Navigation, page saves and ordinary typing do not request export.

## Limits

This change connects the editor to an existing shared draft. Typed generation and refinement in shared mode, provider qualification and physical keyboard acceptance remain separate work.
