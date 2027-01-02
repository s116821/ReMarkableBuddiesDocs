# writer-export-flow Specification

## Purpose
Compose deliberate supplied-text Writer stages with the existing exporter under fresh intent, exact selection and truthful uncertainty boundaries.

## Requirements

### Requirement: Deliberate Writer stages compose with the existing exporter
The component SHALL expose explicit bounded generate-and-export,
refine-and-export, selected-draft export and known-ID reconciliation through the
existing Writer command path, reusing the existing Writer, Ledger and replaceable
note destination with Mem first. Legacy generate/refine/prepare-export SHALL
retain their behavior and SHALL NOT send implicitly. Complete input, identities
and every required credential SHALL validate before durable admission or paid
generation. Subject memory SHALL remain optional; secret values SHALL NOT enter
arguments, reports or ordinary records.

#### Scenario: Direct then deliberate refined re-export
- **WHEN** a fresh direct request succeeds and a later explicit refinement/re-export uses the same correlation with a new effect identity after reopen
- **THEN** the exact generated/refined content is created then updated at the same verified destination note, retaining source scope and all prior attempts.

#### Scenario: Review before submission
- **WHEN** generation or refinement is requested without an explicit sending command
- **THEN** only a durable proposal is produced, and a later selected-draft export sends exactly the deliberately selected current content without another model call.

#### Scenario: Missing destination credential
- **WHEN** a direct sending request lacks required Mem credentials or has invalid input
- **THEN** it refuses before Store admission, model dispatch or destination polling without echoing sensitive input.

### Requirement: Fresh outer intent is distinct from generated or historical state
The joined flow SHALL require a positively fresh observed Ledger admission bound
to the complete outer request before automatic dispatch. Receipt replay, uncertain
admission and a HistoricalGenerated report SHALL NOT authorize model/destination
polling or continuation. The existing Ledger SHALL own this state without a
second registry. A new explicit selected-draft export intent MAY resume a
previously generated proposal, but an uncertain existing export SHALL require
reconciliation before another effect. Reports SHALL distinguish generated,
historical, no-send, uncertain and verified export outcomes.

#### Scenario: Interrupted outer flow
- **WHEN** the draft exists after restart but the outer admission is replayed and export preparation is absent
- **THEN** no model or destination call occurs, and the caller receives an honest interrupted/historical result requiring a new explicit export intent.

#### Scenario: Lost admission acknowledgment
- **WHEN** outer admission commits but its acknowledgment is lost, or its operation ID is reused for changed request content
- **THEN** no fresh grant is reconstructed from stored success and no automatic stage dispatch occurs.

#### Scenario: Uncertain earlier write
- **WHEN** an earlier effect may have been sent and a caller repeats or proposes another effect
- **THEN** existing known-ID reconciliation/no-write-retry rules remain authoritative; a new identity cannot bypass unresolved uncertainty.

### Requirement: Selected Writer content remains bound through export admission
The joined flow SHALL capture the expected root before selected reads and bind
exact draft/source values and revision references into the same atomic
publication that admits the export attempt. Fresh producer completion SHALL
return a private committed snapshot rather than export permission inferred from
serialized Generated fields. Changed/deleted/conflicting root, draft or source
SHALL refuse admission. Checks after admission SHALL use the exact newly
published root/guard/association references returned by that transaction, never
pre-admission or refreshed heads. Outgoing content SHALL freeze at successful guarded
admission and SHALL never be replaced by later reads. Eligibility SHALL be checked
before first destination polling and after pending discovery before the first
write poll; pre-write cancellation/change SHALL yield known no-send. After the
first write poll, cancellation/failure SHALL use the existing truthful uncertainty
boundary and SHALL NOT claim reversal or authorize retry.

For notebook drafts, guarded admission SHALL also bind the exact source archive,
completed-plan lineage and required media identity. Media integrity/availability
SHALL be validated at source use and eligibility boundaries, without reloading a
newer body or inferring freshness from stored stage successes. Legacy inline
source-revision serialization SHALL remain unchanged; notebook revisions SHALL
use an explicit versioned recipe while retaining logical document/selection
scope and existing backend correlation. Prior uncertain exports SHALL refuse new
model stages before cost. Model cost SHALL remain separate from no-send claims.

#### Scenario: Admission publishes its own guard revisions
- **WHEN** guarded admission succeeds without an external change, or a later edit advances one of its returned references
- **THEN** its exact post-admission references permit the unchanged operation and detect the later edit without self-invalidating or refreshing to bless new heads.

#### Scenario: Selection changes before admission
- **WHEN** a selected draft/source/root changes after selection but before export preparation
- **THEN** atomic admission refuses without destination polling instead of accepting a newer root while sending old or substituted text.

#### Scenario: Generation-to-destination cancellation
- **WHEN** cancellation arrives after generation completion and before the first destination poll
- **THEN** the proposal remains historical data but no destination future is polled and no write authority is inferred from its Generated status.

#### Scenario: Change during discovery
- **WHEN** cancellation or selected-state change occurs while destination discovery/readback is pending
- **THEN** the frozen body is not substituted, no create/update is polled and the result preserves a known no-send/stale distinction.

#### Scenario: No-send recording cannot commit
- **WHEN** selected-root deletion/conflict during discovery prevents recording the observed zero-write-poll outcome
- **THEN** the report separates that invocation-local observation from the actual Refused/Storage persistence failure, retains unresolved attempt state and grants no later dispatch authority from the failed recording.

#### Scenario: Write already polled
- **WHEN** a write future was polled before cancellation, response loss or failure
- **THEN** the effect remains bound to its admitted frozen body and is verified/reconciled through the known destination identity without automatic resend or a false no-effect claim.


#### Scenario: Archived proposal and own admission revisions
- **WHEN** a fresh notebook proposal reaches export admission or an intervening archive/plan/draft/root revision changes
- **THEN** exact returned post-admission references allow the unchanged operation and reject changed lineage without self-invalidation or refreshing heads to bless it.

#### Scenario: Blob unavailable before write
- **WHEN** required source media disappears or changes before the first destination/write poll
- **THEN** writing is suppressed without restarting model stages or substituting source, and observed zero writes remain distinct from failed durable no-send recording.

#### Scenario: Final notebook acknowledgment is historical
- **WHEN** a final Generated notebook draft is saved but its current invocation lost acknowledgment
- **THEN** no automatic send grant is inferred; a later explicit selected-draft operation must validate the current exact source/media/plan closure before exporting.

### Requirement: Joined ownership composes with standalone entrypoints
One same-Store joined invocation SHALL span preparation, model waiting, guarded
export admission, destination waiting and result publication using the existing
Writer/export owner mechanisms in a fixed nonblocking order. Standalone paths
SHALL contend with those same owners. No Store index mutex SHALL span network
waits. Cancellation SHALL remain latched and command workers SHALL be joined;
existing model/export bounds and sanitized failures SHALL remain intact.

#### Scenario: Cross-entrypoint overlap
- **WHEN** joined, standalone Writer or standalone export operations overlap on the same Store
- **THEN** competing work reports Busy before unintended admission/provider cost and cannot exploit an independent ignored lock.

#### Scenario: Failed or late generation
- **WHEN** model output fails, is oversized, canceled or stale
- **THEN** no export starts, retained history remains truthful and releasing ownership cannot revive a late result.

### Requirement: Shared stock note saves use the winning document revision

A deliberate stock current-page save in shared mode SHALL retain the exact bound draft, source, destination, correlation and original operation in the selected document. The existing shared Worker SHALL acknowledge the exact admitted save revision before that live request may send to the configured destination. The exporter SHALL recheck the selection at handoff and retain its verified or uncertain outcome through existing conditional publication and recovery.

#### Scenario: A deliberate current-page save wins

- **WHEN** a selected stock request explicitly asks to save and the Worker confirms its exact admitted revision
- **THEN** Buddy may write once using the configured destination and original correlation
- **AND** it reports a save only after verification. A draft-only request makes no destination call.

#### Scenario: A competing revision interrupts a save

- **WHEN** a competing selection supersedes the admitted save before dispatch, or the original request lacks an exact Worker acknowledgment
- **THEN** Buddy sends nothing for that stale request and preserves the selected winner.
- **AND** once Buddy records that the original attempt was unsent, a fresh explicit save can proceed under a new winning admission.

#### Scenario: A write is uncertain or the conversation reopens

- **WHEN** destination acknowledgement is uncertain after dispatch or the conversation reopens
- **THEN** Buddy retains the original attempt and its honest status, with no replay or new authority from stored history.

### Requirement: Shared stock circled saves retain the exact region

An explicit save of a circled part in a shared stock notebook SHALL use the already generated regional draft and its original page, selection geometry, and exact masked source. It SHALL use the selected note export path with the configured destination. Its normal destination association SHALL be separate from whole-page and whole-notebook associations. A draft-only request SHALL make no destination call.

#### Scenario: A deliberate circled save wins

- **WHEN** a circled save has a valid regional draft and the shared Worker acknowledges the exact admitted revision
- **THEN** the existing exporter may send the bound draft once and reports its verified or uncertain outcome.

#### Scenario: The same footprint is saved again

- **WHEN** the same original page and raster footprint match one prior normal regional association in the bound conversation
- **THEN** an update uses that association and retains the newly captured ink and draft. A deliberate separate save has its own correlation.

#### Scenario: The association or write cannot be established

- **WHEN** the regional association is ambiguous, the admitted selection loses, or the previous write remains unresolved
- **THEN** Buddy preserves the draft and follows the existing refusal or reconciliation behavior without sending another write.

### Requirement: Save a displayed shared Writer draft from the installed editor

After presenting a full current-page Writer draft in a shared conversation, Buddy SHALL accept a deliberate reviewed Save through the enabled editor on that page. It SHALL retain the exact command before clearing the input and require the same verified draft after clearing. Only the existing shared export owner may send the selected draft to the configured destination.

#### Scenario: Save the draft and continue

- **WHEN** the user submits “save that note” above the verified draft and the shared Worker acknowledges the admitted revision
- **THEN** Buddy SHALL offer the existing note and correlation to the destination once, without asking the model to regenerate it
- **AND** Buddy SHALL report the actual outcome on the unchanged page and allow a further Reader question in that conversation

#### Scenario: Leave after submitting

- **WHEN** the editor has verified the cleared page and the user navigates elsewhere while the export is in flight
- **THEN** Buddy SHALL keep the original note and destination and SHALL NOT type feedback on the newly opened page

#### Scenario: No authority to send

- **WHEN** the draft is only a notice, the visit changes before the editor verifies the cleared page, the selected draft changes before export, the editor cannot confirm clearing, or the command was already consumed
- **THEN** Buddy SHALL NOT send that command to the destination
- **AND** ordinary typing, page saves and reopening a conversation SHALL NOT repeat an export

### Requirement: Local handwritten Writer saves retain the draft and exact scope

The installed local source submission SHALL distinguish an explicit save of a current page, circled region or complete notebook from a request to review a draft. An admitted save SHALL use the fresh guarded draft, current source and configured destination through the existing export journal. Default associations SHALL use the original page, exact admitted regional footprint, or original notebook respectively. A deliberate separate save SHALL have a distinct correlation. Stale source or destination admission SHALL prevent a write, and an uncertain earlier attempt SHALL remain available for reconciliation without automatic replay.

#### Scenario: Save the same current page again after placement was refused

- **WHEN** a later explicit local save uses the same original document and page, even if its Buddy page was unbound or the earlier placement was refused
- **THEN** Writer resolves the original applicable note association, retains the new draft and uses the guarded destination path once.

#### Scenario: Save a circled region or complete notebook

- **WHEN** an explicit save has verified masked content and one exact regional association, or complete ordered notebook acquisition
- **THEN** Writer retains the draft and regional proof or notebook source and uses the corresponding association. A change to ink within the same proven footprint does not create a separate regional association.
- **AND** unverifiable regional matches, unavailable acquisition or unresolved destination state authorize no additional write.

#### Scenario: The user requests review or leaves the save ambiguous

- **WHEN** the user requests review or the recognized save leaves its supported source or intended effect ambiguous
- **THEN** Buddy makes no destination call. An ambiguous recognized save retains the literal request and clarification in the conversation.

#### Scenario: A save result exceeds the presentation bound

- **WHEN** the bound page cannot display the full draft and actual save outcome together
- **THEN** Buddy may display a compact truthful result under the same guarded placement, while retaining the full draft and save association without a second destination write.

Source: [local save and refused-placement controls](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/workflow/resident_source/tests/shared_source_submission.rs#L1544) and [scope, ambiguity and size controls](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/workflow/resident_source/tests/shared_source_submission.rs#L1709-L1743).
