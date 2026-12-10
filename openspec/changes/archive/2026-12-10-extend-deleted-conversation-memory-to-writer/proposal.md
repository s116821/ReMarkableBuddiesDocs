## Why

Ordinary Reader already omits memory attributed to a deliberately removed conversation. Ordinary Writer can still send the same facts in a new draft or refinement, even after the user has removed the originating history from Buddy's Store.

## What Changes

- Apply the existing retained-deletion and provenance checks to ordinary Writer generation and refinement, including whole-notebook requests.
- Preserve contextual eligibility after deleting only the native Buddy page. Keep independently sourced facts eligible after deliberate history removal.

## Capabilities

### Modified Capabilities

- `subject-memory` — Extend ordinary model-context provenance filtering from Reader to Writer.

## Impact

This change affects ordinary Buddy model input. Raw memory inspection and selected/shared routes remain outside this change.
