# Historical conversation ledger

## Purpose

Provide ordinary schema-one historical conversation persistence over the shared Store without activating Reader/provider or selected/native behavior.
## Requirements
### Requirement: Atomic historical identity and chronology
The historical library SHALL persist stable conversation, turn, operation and correction identities with exact text and Reader/Writer mode facts using the existing Store. It SHALL publish atomic root/record/receipt transactions, compare complete observed head sets and return an identical historical acknowledgment for an identical retry without restoring deleted current state. Source: REM-37 durable identity, exact history and interruption requirements; historical 18e1a741. The fact-only outcome API SHALL additionally allow an ordinary interpreted Reader user turn with no completion evidence to record Failed with ProviderFailure or Canceled with Canceled, retaining exact verified text and all immutable facts. This narrow transition SHALL require the explicit corresponding reason and SHALL NOT permit reason-free advance, changed text, Writer transitions, selected/native admission, replayed effects or reconciliation bypass.

#### Scenario: Reopen and retry
- **WHEN** mixed-mode turns are reopened or an operation is retried after a lost acknowledgment
- **THEN** exact chronology and text survive, identical retries do not duplicate records, and changed-content or stale-head writes refuse without partial publication.

#### Scenario: Incomplete or conflicting chronology
- **WHEN** relevant records conflict, allocated sequence coverage is missing, or a relevant schema is unknown
- **THEN** historical inspection refuses a falsely complete view while retaining stored evidence and unrelated legacy records.

#### Scenario: Context fails after interpretation
- **WHEN** an ordinary Reader question was verified and persisted as interpreted, but contextual generation fails or progress is canceled before a draft/output
- **THEN** the existing atomic root/turn/outcome-fact transaction retains the exact question and records Failed/ProviderFailure or Canceled/Canceled without an assistant turn or effect permission.

#### Scenario: Narrow terminal reason and text guards
- **WHEN** the caller changes interpreted text, omits or changes the corresponding reason, requests another terminal transition or targets an interpreted Writer turn
- **THEN** this additional transition refuses with no partial record change, while previous transitions and reconciliation guards remain unchanged.

### Requirement: Retain complete source evidence and historical capture facts
The library SHALL retain every ordered source image and required native-parent
image with exact bytes, digest, dimensions, crop/transform and recorded observation
provenance. It SHALL also retain explicitly supplied normalized text as its own
immutable typed Source record with exact ordered text, locations, source and
normalized digests, and extractor revision; these SHALL NOT imply original-byte,
OCR or native qualification. It SHALL retain full image decoding and geometry
validation before publication, validate complete required content before
publication/readback, distinguish unavailable required committed content from
explicitly omitted imported media, and retain references after logical deletion.
Existing Source1 image/capture serialization SHALL remain unchanged; new
normalized-text Source records SHALL use explicit domain 2 with schema/shape
validation. Source: REM-37 all-screenshots/provenance/coordinates requirements;
accepted historical and SDK regressions; bounded REM-23 supplied-text consumer.

For explicit notebook processing, the library SHALL retain complete canonical
normalized-document JSON as required content-addressed media with a Source3
descriptor, exact typed envelope media and original source-turn linkage. Plan and
stage facts SHALL be separately typed non-visible Conversation3 records; they
SHALL NOT replace user history or become native Completed turns. Supported
historical reads/retained-media/whole owned backup and restore SHALL traverse the
complete required source and processing closure. JSON media SHALL retain its own
role without invented image dimensions or native capture qualification. Narrow
cleanup/native receiving SHALL explicitly refuse unsupported new data before
mutation/publication instead of silently ignoring references.

#### Scenario: Prepared image readback
- **WHEN** a valid ordered image request or synthetic SDK capture is persisted and reopened
- **THEN** original and parent bytes, ordering and historical facts read back exactly without recapture or a native effect.

#### Scenario: Corruption and omission
- **WHEN** image decoding/geometry is invalid, required committed content is corrupt, or imported coverage explicitly omits media
- **THEN** invalid publication or complete-context claims refuse, while declared omission remains distinguishable from corruption and retained historical text remains inspectable where permitted.

#### Scenario: Normalized text survives restart
- **WHEN** a Writer request with explicit normalized source text is persisted and reopened
- **THEN** exact supplied unit order, text, page/section locations and digest/revision facts remain available through its linked Source record without a synthetic image or native observation claim.

#### Scenario: Archived notebook after source file disappears
- **WHEN** a larger normalized input was committed, the input file disappears and its draft is refined after reopen
- **THEN** exact units, locations, digests and processing references read from committed archive media without recapture, cache fallback or changed-input substitution.

#### Scenario: Required archive or retained reference
- **WHEN** archive media is corrupt/missing, explicitly omitted on import, retained after logical deletion or shared by another retained revision
- **THEN** availability states stay distinct, complete-source/model/write claims refuse where required, and reference-safe retention never collects still-referenced bytes.

#### Scenario: Historical projection stays non-native
- **WHEN** an archive's document identity matches a native document UUID or later drafts reuse its original source
- **THEN** exact same-conversation origin linkage is required, later references remain valid without rewriting origin, and historical projection grants no native document ownership or receiving/execution permission.

### Requirement: Exact bounded historical context
The ordinary historical context API SHALL preserve exact eligible interpreted/completed turns and correction links, require explicit ranges when configured bounds are exceeded, and refuse unknown provider token bounds rather than summarize or truncate silently. Its bounded Store snapshots SHALL include relevant tombstones/conflicts and refuse oversized metadata instead of returning partial history. Source: REM-37 exact context requirement and accepted inspection/context regressions.

#### Scenario: Context exceeds limits
- **WHEN** a full historical view exceeds byte, turn or caller-counted token limits, or a provider limit is unknown
- **THEN** assembly returns an explicit refusal and preserves the full ledger for a deliberate range selection.

### Requirement: Lightweight export correlation and historical authority boundary
The library SHALL retain lightweight stable export markers and associations,
resolve only an exact unique backend/scope/revision match, and expose ambiguity
or uncertainty. A stable association SHALL support distinct deliberate export
operations and changed source revisions after confirmed completion, retaining
each operation's immutable attempt facts, historical receipts and complete
expected-head checks. An uncertain attempt SHALL require reconciliation before
a new export cycle. A positively known no-send Canceled/Failed attempt MAY begin
a new deliberate effect UUID under current heads without replaying its old effect.
Older records SHALL remain readable without being promoted
into verified current remote-body or dispatch authority. Saved binding, capture,
completion, retry and export facts SHALL NOT confer current native observation,
effect permission or selected causal-view authority.
Source: REM-37 lightweight export and historical-not-live requirements; current roadmap and later chronology; prepared-note export increment.

#### Scenario: Ambiguous export discovery
- **WHEN** exact marker discovery finds conflicting native notes or incomplete scope/revision evidence
- **THEN** reconciliation reports conflict or uncertainty without creating a native note or selecting a winner.

#### Scenario: New revision preserves stable note identity
- **WHEN** a new export operation follows a confirmed completed attempt using current expected heads
- **THEN** it may advance source revision while retaining correlation/backend/source scope and verified native identity, and old operation retries still return their original historical acknowledgment.

#### Scenario: Prepared operation is replayed
- **WHEN** preparation is retried, won concurrently or committed with a lost acknowledgment
- **THEN** its historical result does not grant fresh dispatch, and the caller must reconcile the known external identity without resending the effect.

### Requirement: Library delivery preserves runtime and feature boundaries
This increment SHALL expose the ordinary historical library without changing installed Reader/provider/native behavior, selected mode admission or legacy storage ownership. The exact SDK dependency SHALL disable default features for ordinary builds, enable mock only in test builds and preserve serialized historical SDK provenance. Source: bounded main delivery design and current SDK compatibility verification.

#### Scenario: Ordinary build versus mock tests
- **WHEN** ordinary non-test features and synthetic SDK tests are examined separately
- **THEN** ordinary consumers do not acquire mock/development-capture through this dependency, tests explicitly identify synthetic evidence, and historical SDK source markers retain their original meaning.

### Requirement: Historical page associations are read atomically without effect authority
The historical Ledger SHALL inspect a desired conversation and exact document/page binding through one bounded Store snapshot that includes unavailable-commit status under the same lock. It SHALL retain all matching conflict heads, validate the historical conversation/receipt from that cloned snapshot without refreshing current heads, reuse the existing deterministic binding identity and return only immutable historical evidence or typed unresolved outcomes under historical-binding-projection-contract.md. Request-evidence validation SHALL select evidence/receipt envelopes from that same snapshot and validate only their pinned immutable references and original transaction afterward under a shared bounded read budget. It SHALL create no Store record, ownership lease, native receipt or effect permission.

#### Scenario: A saved root and binding agree
- **WHEN** a complete bounded snapshot contains one valid live conversation root and its matching historical binding for the queried document/page
- **THEN** inspection returns the original historical receipt and both snapshot revision IDs, without promoting saved evidence to current native reuse or insertion authority

#### Scenario: Stored association is missing or uncertain
- **WHEN** root or binding heads are missing, conflicted, tombstoned, unbound, bound elsewhere or owned by another conversation
- **THEN** inspection returns an explicit unresolved outcome and never treats stored absence as native page absence

#### Scenario: Snapshot or receipt cannot be validated
- **WHEN** unavailable commits, invalid identities, malformed historical records/receipt, incomplete chronology or item/metadata bounds prevent a consistent inspection
- **THEN** inspection refuses without refreshing current heads, writing or performing native operations

#### Scenario: Durable request evidence accompanies the historical binding
- **WHEN** the snapshot contains request evidence
- **THEN** inspection validates its exact snapshot evidence/receipt pair and bounded immutable references/original transaction; missing or replaced receipts and inconsistent evidence refuse without a second operation-head lookup

### Requirement: Resident source history preserves distinct historical provenance
The proposed resident historical evidence bridge SHALL use the existing Ledger and Source schema2 record boundary under resident-source-handoff.md. It SHALL atomically retain original validated pixels, historical runtime/operation/source correspondence and every actual ordered provider image with the Prepared turn/root CAS. It SHALL preserve other evidence variants and confer no live observation, binding/adoption, selected-context or output authority. Missing or inconsistent stored media SHALL refuse without recapture or legacy relabeling.

#### Scenario: A resident batch is delivered to proposal and independent verification
- **WHEN** preparation is acknowledged and the stored evidence passes strict schema/link/hash/image checks
- **THEN** both calls use the same persisted provider bytes and the source remains ResidentHistoricalUnqualified

#### Scenario: A restored resident parent or derivative is absent
- **WHEN** retrieval cannot verify all required committed media
- **THEN** image-dependent use refuses without querying the device, substituting another source or issuing an effect permit

### Requirement: Resolve the resident answer conversation before preparing a repeat request
Given a fresh resident Reader capture, a request SHALL prefer the currently bound
Buddy page. If the source is a separate page, its immediate successor is eligible
only when the binding identifies the exact source and the native profile, adapter
and ordered page IDs agree. The Prepared turn SHALL append to that conversation
using the selected root revision and a fresh exchange. Conflicts or changed
associations SHALL refuse reuse. Before navigating or writing, the app SHALL
recheck the selected binding revision and confirm the current native facts.
A resumed request with an unavailable target SHALL refuse insertion.

#### Scenario: A new trigger on a question with its existing answer page
- **WHEN** fresh capture identifies the question and its bound adjacent answer
- **THEN** the Ledger prepares a fresh exchange on the existing conversation
- **AND** output uses the exact adjacent page after live admission
- **AND** a missing or changed binding does not result in a duplicate page

### Requirement: Fresh conversation after deletion of a bound Buddy page

When the user deliberately asks a new question on the original source page after deleting its previously confirmed Buddy page, Buddy SHALL open a new adjacent page with a distinct conversation ID before invoking the model. Buddy SHALL retain the previous conversation in the store. Its exchanges SHALL remain eligible for ordinary contextual retrieval until the user deletes the stored conversation, without becoming turns in the new conversation.

#### Scenario: New question after the answer page was deleted
- **WHEN** Buddy has confirmed deletion of the old bound page and the user makes a fresh hold on the handwritten source
- **THEN** the replacement conversation starts with the new exchange and preserves the old conversation separately
- **AND** only the new request may produce a reply or page change there. Buddy never replays an operation or answer from the deleted page.
- **AND** future questions reuse the replacement while its binding remains current, including after the service restarts.

#### Scenario: The user also deletes the stored conversation
- **WHEN** the user removes the orphaned conversation from the store before making the fresh request
- **THEN** the fresh request can still start its own conversation. Buddy keeps the deleted conversation out of future contextual retrieval.

#### Scenario: The user leaves the notebook or an earlier write is unresolved
- **WHEN** the user leaves the page, a surviving page has moved, or Buddy cannot establish the outcome of the earlier creation
- **THEN** Buddy preserves the original request and its binding without inferring a deletion or redirecting the previous answer.
