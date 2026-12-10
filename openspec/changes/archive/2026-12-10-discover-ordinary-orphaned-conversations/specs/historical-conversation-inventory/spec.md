## ADDED Requirements

### Requirement: Confirmed deleted-page discovery for ordinary conversation history

The Linux producer SHALL accept the opt-in invocation `--inspect-conversations --deleted-pages` for supported ordinary Local-only history under the existing inventory custody and bounds. It SHALL match a current ordinary conversation's authoritative stock notebook binding to explicit supported deletion metadata for the exact bound document and answer page, reading only the targeted metadata needed to establish that match. It SHALL use the existing closed version-one status fields with scope `ordinary-confirmed-deleted-pages`. A complete response SHALL provide the exact count and a unique UUID-sorted array of `{conversation,title}` rows with titles of 1–160 UTF-8 bytes. A refusal SHALL expose no partial candidates or count. The existing invocation without `--deleted-pages` SHALL retain its current version-one shape and meaning.

#### Scenario: Stock metadata confirms deletion of a bound page

- **WHEN** a current ordinary conversation's authoritative binding and supported stock metadata establish that the exact bound answer page was deleted
- **THEN** discovery includes the conversation and its bounded title and conveys no deletion permission or native effect

#### Scenario: No positive page deletion evidence

- **WHEN** the exact page is live, has moved, is merely absent, or the conversation has no authoritative binding
- **THEN** those observations alone do not identify an orphaned conversation

#### Scenario: Required metadata cannot be inspected

- **WHEN** required metadata is unavailable, unsupported, invalid, ambiguous or beyond the admitted bounds
- **THEN** the producer reports an honest refusal rather than a complete empty or partial result
