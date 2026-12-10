# Historical conversation inventory

## Purpose
Provide a bounded ordinary conversation-root candidate list for explicit selection
before a fresh existing conversation inspect/prepare, without evaluating eligibility
or granting mutation/native/runtime authority.

## Requirements

### Requirement: Complete bounded ordinary root candidates
The Linux producer SHALL expose a separate parameterless conversation-root candidate
inventory with at most sixteen unique sorted current ordinary schema-one value-root
IDs. It SHALL classify complete retained Conversation history with original domain
decoders, exclude singleton tombstoned roots, refuse conflicting/unsupported/type-
reused roots and too many candidates without a partial list, and distinguish a
complete empty candidate set from unavailable state. Candidate presence SHALL NOT
evaluate descendant eligibility or replace explicit selection and fresh existing
conversation inspect/prepare. Source: selective owned-data management and the
delivered explicit-ID conversation maintenance contract; contract.md.

#### Scenario: Mixed retained and current roots
- **WHEN** valid ordinary retained history contains live and tombstoned roots within the admitted budgets
- **THEN** the complete list contains only singleton current value-root IDs in deterministic order, with no text, native IDs, eligibility or deletion permission.

#### Scenario: Ambiguous or oversized discovery
- **WHEN** root identity/history/heads are unsupported or conflicting, discovery work cannot fit, or more than sixteen current candidates exist
- **THEN** the producer emits an explicit sanitized refusal with no partial candidate list or fabricated complete zero result and changes nothing.

### Requirement: Existing-only bounded payload-read custody
The inventory SHALL reuse safe existing ordinary Store/mode and fixed inactive-unit
observation under shared whole-generation and cumulative read/work bounds, retaining
custody through output/failure. It SHALL decode owned persisted records without
claiming metadata-only behavior, reserve work before decoding/visits, preserve
staging/history/media/original documents and never initialize, repair, mutate or
contact credentials/providers/native pages. Non-Linux SHALL refuse before input,
Config, storage or OS access. Source: existing maintenance custody and budget rules;
contract.md.

#### Scenario: Owner or custody unavailable
- **WHEN** inactivity, original headers/Config/lease, supported ordinary mode or bounded recovery cannot be established
- **THEN** no candidate state or mutation authority is emitted and every existing file remains unchanged.

### Requirement: Independent closed discovery report
The inventory SHALL use a distinct closed version-one report and early route,
preserving all existing operation values, reports and defaults. Complete/refusal
and output-loss behavior SHALL be bounded and explicit; reports SHALL grant no
native/runtime, physical-reclamation or mutation authority. Source: independent
producer compatibility and public/manual requirements; contract.md.

#### Scenario: Early refusal and lost output
- **WHEN** invocation is unsupported/conflicting or output fails after admission
- **THEN** ordinary runtime startup is avoided, protected values are not echoed in supported reports, custody is retained through output failure and no second report or data action follows.

The full version-one wire, complete retained-root classification, independent
Config/mode allowances and shared Store work/custody limits are specified in the
[detailed contract](../../changes/archive/2026-10-23-inspect-historical-conversation-candidates/contract.md).
Executed checks, original failures and runtime/consumer limitations remain in the
paired archive's verification.md. Fixture/source results do not establish a
qualified actual-unit/tablet or installed Manager flow.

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
