## Context

The ordinary deletion transaction tombstones the conversation root. Saved SubjectMemory facts have one declared provenance tuple and are stored independently.

## Decisions

Check for positive retained root-deletion evidence when ordinary Reader retrieves facts, before applying claim-level conflict and relevance selection. Resolve source-only references through recognized stored Source records. Require the existing conversation link for turn provenance. Apply eligibility to each record independently, while preserving conflict handling for competing revisions of a single logical fact.

A missing root, removed native page, or unresolved identity cannot prove conversation deletion. A confirmation flag does not establish an independent source for a fact whose provenance still points to the deleted conversation. The schema has no representation of multiple independently verified contributors to one fact or of derivation embedded in unstructured text.

## Scope

Keep memory records and their explicit management tools. Cover the regular Reader answer request with a modeled provider that captures exactly what it receives.
