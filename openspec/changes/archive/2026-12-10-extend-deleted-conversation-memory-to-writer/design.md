## Context

Ordinary Reader uses the retained conversation tombstone and original source ownership to filter model context. Ordinary Writer currently retrieves from the unfiltered memory view.

## Decisions

- Route ordinary Writer generation and refinement through the same provenance-aware view as ordinary Reader. Include existing whole-notebook generation and refinement at the frozen reducer snapshot boundary.
- Apply the existing fact-level provenance check before claim ranking. Recognize direct conversation references and source-only references resolved through retained Store records. Existing conflict and retrieval rules still apply to independent facts.
- Treat an explicit backend conversation tombstone as positive deletion evidence. Native page deletion or an absent page alone preserves contextual eligibility. Neither kind of deletion changes raw memory inspection in this change.

Verification uses ordinary model inputs with modeled providers. Preserve selected/shared admission and the notebook reducer's existing replay and reservation contract.
