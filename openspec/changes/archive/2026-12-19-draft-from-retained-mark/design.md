## Context

The [typed route](https://github.com/s116821/ReMarkableBuddies/blob/761e064e0b8c3a3b554aa7562d42208c039fc494/src/conversation/receiving/answer.rs) already receives the saved question context and the mark from its bound page. The generic note route uses a transcript even when the request specifically names the mark.

## Decisions

- Let the existing response distinguish a new marked note from a transcript draft or refinement. The model supplies no identifiers or coordinates.
- Use only the submitted turn's inherited, interpreted target from the bound source. Reuse the stored-target mask and handwriting normalization. The existing submission owns this exchange. Do not enqueue a second gesture.
- Retain the same regional provenance through later refinement. Drafting does not authorize export. An unavailable selection, including a storage route without access to the required source, must not fall back to a broader note.

## Verification

Exercise the saved selection with unrelated content outside it, a missing or foreign selection, and a normal conversation note. The hosted scenario models the page and model. The [installed Writer check](https://github.com/s116821/ReMarkableBuddiesDocs/blob/44d16497732fabc010be97d6f219ff4c5e211a0d/openspec/changes/generate-writer-note-from-current-target/tasks.md) still requires the real tablet.
