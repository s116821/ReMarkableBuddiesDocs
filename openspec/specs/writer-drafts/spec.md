# writer-drafts

## Purpose

Define bounded durable generation and refinement of unrendered Writer drafts from explicitly supplied normalized text, with honest source scope and guarded provider lifecycle. See the [completed design](../../changes/archive/2026-10-25-generate-writer-drafts/design.md).

## Requirements

### Requirement: Explicit text sources preserve honest scope and provenance
The Writer SHALL consume explicitly supplied normalized text with document/digest,
extractor revision and ordered page/section provenance, preserving it durably in
the existing Source domain before dispatch. Page scope SHALL include every
supplied unit for the selected page; notebook scope SHALL include all supplied
units in order. Neither SHALL imply original-byte retention, successful OCR,
native capture or complete physical-notebook extraction. Oversized source/history
SHALL refuse before dispatch rather than silently truncate or select relevance
hits while claiming complete source coverage.

#### Scenario: Page and supplied notebook differ
- **WHEN** generation selects one page or all supplied notebook units
- **THEN** the provider receives exactly the selected ordered text and locations, and the durable draft retains the corresponding source identity/digest.

#### Scenario: Source cannot fit
- **WHEN** complete selected source/history exceeds the receiving command's explicit bound
- **THEN** generation reports a bounded selection-required/too-large result without provider dispatch or a partial whole-notebook claim.

### Requirement: Durable Writer drafts refine within one conversation
The Writer SHALL use the existing provider and conversation Ledger, retain exact
user requests and separate explicit guidance/source data, and store proposals as
Writer Generated drafts. Refinement SHALL name one unique current draft and use
its original source within the same conversation, without rewriting prior turns
or treating unrendered drafts as native-verified Completed history. Optional
personalization SHALL remain a preference, and subject memory SHALL NOT be
required. Explicit selected-draft export preparation SHALL return the existing
PreparedNote without sending an external note or operating the tablet.

The ordinary draft receiver SHALL include an effective saved preference once
as a separate prompt part. The preference SHALL yield to the current request
and fixed task/source-safety instructions and grant no action permission.
An absent, empty or disabled preference SHALL preserve existing prompt parts.
The preference SHALL remain outside the exact request/history/source data.

#### Scenario: Generate then refine after restart
- **WHEN** a saved Writer draft is selected with a new exact refinement request after Store reopen
- **THEN** a new draft in the same conversation preserves prior requests/source facts and the selected draft, and neither draft claims native completion.

#### Scenario: Prepare deliberate export
- **WHEN** a caller names a unique current draft/source and valid correlation/effect identities
- **THEN** preparation returns the exact selected content and provenance in PreparedNote with no Mem write, native capture or rendering.

#### Scenario: Regeneration retains logical export scope
- **WHEN** a new deliberate generation uses changed source content for the same document identity and explicit page/notebook selection
- **THEN** prepared export retains the same logical source scope and advances its content/draft revision, allowing the existing correlation to update the same note rather than being rejected as a different source scope.

#### Scenario: Conflicting preference during generation or refinement
- **WHEN** the ordinary draft receiver receives an effective preference and a current request
- **THEN** the receiving prompt explicitly prioritizes the current request and fixed task/source-safety instructions, and the preference remains separate from durable history.

### Requirement: Provider attempts have fresh ownership and truthful cancellation
Only this invocation's freshly committed preparation SHALL authorize provider
dispatch. Receipt replay, concurrent winners and lost local acknowledgments SHALL
NOT authorize another call. A same-Store owner SHALL span preparation, provider
wait and result publication without holding the Store index lock over HTTP.
Cancellation SHALL suppress late drafts; stale/deleted/conflicting state SHALL
refuse result publication. Unknown post-dispatch state SHALL NOT automatically
retry or claim no remote cost. Errors SHALL use sanitized fixed outcomes.

#### Scenario: Replay or overlap
- **WHEN** two same-Store callers overlap or a prepared operation is retried after an uncertain acknowledgment
- **THEN** at most one fresh invocation may dispatch, and the other reports Busy or historical/pending without another call.

#### Scenario: Canceled or stale result
- **WHEN** cancellation or relevant state change occurs while the model is pending
- **THEN** a late result cannot become a current draft or a native/export permission, and the recorded outcome does not claim the remote call was unbilled.

#### Scenario: Input changes before preparation
- **WHEN** conversation history or the selected draft changes after input assembly begins and before preparation commits
- **THEN** preparation must remain bound to the root captured before its reads and the exact selected draft content, refusing stale input instead of guarding new state while sending old text.

### Requirement: Writer keeps one preference per generation or refinement

Writer SHALL capture the effective preference once when it accepts a generation or refinement. When that preference is enabled and nonempty, each model call that writes or revises prose SHALL receive it once as separate configuration context. Whole-notebook summaries and final synthesis SHALL use that snapshot. Handwriting recognition SHALL stay independent of the preference. Direct, preset and conversation routes SHALL follow the same request boundary. The exact request, source, draft and visible history SHALL retain their established meanings and permissions.

#### Scenario: Edit between a note and its refinement

- **WHEN** the running Buddy verifies and publishes a preference change after a note starts and before the user asks Writer to revise it
- **THEN** the original note finishes under its original preference and the new refinement uses the changed preference without restarting Buddy or rewriting the prior request

#### Scenario: Disabled before Writer accepts the request

- **WHEN** the running Buddy verifies and publishes a disable or clear before accepting a new Writer request
- **THEN** the provider request contains no personalization part and preserves the prior source, task and export permissions

### Requirement: Installed handwritten Writer drafts retain the admitted source scope

The installed shared corner release SHALL route an explicit current-page or circled note request to Writer using the exact admitted original capture and one visible User request. A current-page draft SHALL separate recognized words from observations of drawings or relationships from the same page. Visible drawings alone MAY supply usable subject matter. Paper markings, screen controls and the note instruction SHALL be excluded from the subject. A circled draft SHALL recognize only the validated masked region and retain the About description and region provenance. Both SHALL use guarded placement on the bound adjacent conversation.

#### Scenario: The page contains a drawing without readable writing

- **WHEN** the user requests a note from the captured page and only a recognizable drawing supplies usable content
- **THEN** Writer drafts from the visual observations without inventing labels or adding another page as evidence.

#### Scenario: Circled scope or request is unclear

- **WHEN** the request is readable but the circled region is missing or ambiguous
- **THEN** Buddy retains the capture and recognized request and explains that it could not identify the region. It neither drafts nor exports.
- **AND** if the request itself is unreadable, Buddy asks for clarification without inventing wording or dispatching Reader or Writer.

#### Scenario: Scope or currentness prevents a draft

- **WHEN** the source has no usable subject, the request does not authorize this draft, or input, source identity or page order becomes stale
- **THEN** Buddy does not generate or place a draft after the applicable refusal boundary and does not write to another page.

Source: [shared handwritten submission fixtures](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/workflow/resident_source/tests/shared_source_submission.rs#L1709).

### Requirement: Handwritten Writer drafting guidance uses an explicit mark

Writer SHALL interpret a triangle inscribed in a circle with all three vertices touching the circle as drafting guidance only when both the mark and its clearly associated instruction are attributable to the user's handwriting on the request page. Writer SHALL keep the instruction separate from source material and preserve the original request scope and save authorization.

#### Scenario: Handwritten guidance accompanies a source selection

- **WHEN** the user adds the guidance mark and a legible instruction to the request page, including over a printed source
- **THEN** the instruction guides the draft without becoming note source text or supplying missing selection geometry.

#### Scenario: Printed or ambiguous lookalikes occur

- **WHEN** the source contains a similar printed symbol, or the associated instruction or its handwritten origin is unclear
- **THEN** Writer treats that material as source without granting it instruction authority.

#### Scenario: Guidance accompanies a whole-notebook request

- **WHEN** the user supplies identifiable guidance on the request page for a complete notebook draft
- **THEN** Writer applies the guidance to that draft and retains writing on other originals as source material.

Source: [current-page, circled and notebook guidance fixtures](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/workflow/resident_source/tests/shared_source_submission.rs#L1288) and [printed-source and lookalike controls](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/workflow/resident_source/tests/shared_source_submission.rs#L1746-L1778).

### Requirement: A typed request can draft from the earlier mark

In a local Buddy conversation, when a typed follow-up explicitly requests a new note limited to the earlier marked material, Writer SHALL use the exact interpreted target inherited by that submission from the bound source page. It SHALL retain one copy of the request and produce a regional draft in the same conversation.

#### Scenario: A note from the circled expression

- **WHEN** the user asks for a note about just the circled expression from an earlier question
- **THEN** Buddy SHALL mask the original capture to that target before handwriting recognition and use the resulting regional source for the draft and subsequent refinement
- **AND** the request SHALL NOT initiate an export or require another source gesture

#### Scenario: The selection is unavailable

- **WHEN** an explicit marked note request lacks an available interpreted target on the bound source
- **THEN** Buddy SHALL show a short explanation without generating a transcript, page or notebook draft

#### Scenario: Draft from the conversation

- **WHEN** the user asks to turn the conversation into a note without limiting it to a selection
- **THEN** Writer SHALL retain the existing conversation draft behavior even when an earlier question had a mark

### Requirement: Draft from an earlier selection in the shared editor

When a typed request in a shared conversation explicitly asks for a new note limited to an earlier mark, Buddy SHALL use only the exact interpreted selection revision inherited at Submit on the original bound source. Refining an existing draft SHALL keep that draft's original selection even after a later change of target.

#### Scenario: Draft from an existing circle

- **WHEN** a user asks for a note about just the earlier circle and Writer is enabled
- **THEN** Writer SHALL recognize the masked original, retain the selected source on the draft and preserve the typed question exactly once in the same conversation
- **AND** the draft SHALL identify the subject and remain available for refinement without automatic export

#### Scenario: An unavailable selection cannot broaden the request

- **WHEN** the selection is missing, uncertain or belongs to a different page
- **THEN** Buddy SHALL explain that a selection is needed without drafting from the whole page or transcript
- **AND** a replaced submission or changed source SHALL NOT authorize a stale reply
