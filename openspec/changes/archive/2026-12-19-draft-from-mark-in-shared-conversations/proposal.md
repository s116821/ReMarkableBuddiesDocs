## Why

A shared conversation can draft from the transcript, but “make a note from just the circled part” always reports that the mark is missing. Reader can already supply the exact marked source to the typed question.

## What Changes

- Let a typed request reuse a valid earlier selection in a shared conversation.
- Keep one user message and one regional draft in that conversation. Preserve the explanation when the selection is unavailable.

## Capabilities

### Modified Capabilities

- `writer-drafts` covers an earlier selection reached through the shared editor.

## Impact

Buddy reuses the existing regional recognition and draft stages. No change to page creation, shortcuts, sync enrollment, stored schemas or export authorization.
