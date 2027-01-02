# conversation-context

## Purpose

Define the implemented selected historical context, capture-byte retrieval and read-only Buddy binding inspection APIs. Historical records and candidates do not authorize native effects. Controlled Reader preparation remains recording-test-only; no production selected-source adapter or bootstrap is supplied by these APIs.

## Requirements

### Requirement: Pinned selected conversation context
Selected conversation context SHALL derive current turns and source records only
from one validated selected causal snapshot, excluding retained and all-history
losing branches. It SHALL retain existing complete chronology and explicit budget
refusals and SHALL NOT grant restored/native effect authority.

#### Scenario: Replacement during context assembly
- WHEN a caller captures selected context and a replacement occurs during token counting
- THEN the context preserves the captured winner's exact records and media coverage without resolving the new head, holding admission across the callback or granting current effect authority.

#### Scenario: Incomplete or over-budget selected history
- WHEN selected allocated chronology is incomplete or explicit context limits are exceeded
- THEN context refuses instead of dropping, summarizing, rewriting or substituting retained turns.


### Requirement: Pinned selected capture bytes
Selected capture retrieval SHALL preserve existing SDK historical, legacy and
development evidence classification and exact acquisition-parent/provider bytes
from one validated current selected causal snapshot. It SHALL require complete
live conversation chronology and current source links, use only selected included
media and existing image/receipt validation, and SHALL NOT reconstruct native
qualification or effect authority.

#### Scenario: Losing capture or retained omitted bytes
- **WHEN** an all-history losing capture shares the selected capture ID, or selected media is deliberately omitted while retained bytes still exist
- **THEN** retrieval uses only the selected current capture and its included media, and refuses omitted required capture bytes rather than substituting the losing or retained copy.

#### Scenario: Exact historical variants and stale selection
- **WHEN** existing selected legacy, SDK historical or development capture bytes are retrieved
- **THEN** acquisition parents, completion correspondence and provider image order remain exact under the existing variant validators; stale tokens and inconsistent image facts refuse without recapture, publication, provider calls or native authority.


#### Scenario: Pending publication cannot promote omitted winner media
- **WHEN** a fresh pending intent requests media omitted from the selected winner while identical retained bytes remain available
- **THEN** public pending publication and controlled Reader preparation refuse before their live source or plan verification, leave the selection and receipt state unchanged, and cannot promote retained bytes into selected inclusion; exact historical retry remains evidence only.

### Requirement: Current selected Buddy binding inspection
Buddy binding inspection SHALL use the existing token-checked selected admission,
deterministic Ledger binding key and validated selected causal closure. A candidate
SHALL require exact current live Root and Binding heads linked to the requested
conversation/document/page, complete relevant chronology and consistent ownership.
It SHALL retain exact historical receipt and selection/revision provenance without
reconstructing native or effect authority. The actual Workflow consumer SHALL
bind the result to complete matching SDK observations and SHALL perform no device,
provider or publication actions.

#### Scenario: Current binding across Store reopen
- **WHEN** the actual Workflow consumer inspects a current linked binding after the real Store is reopened with the same accepted selection
- **THEN** it returns the exact selected receipt, root/binding revisions, token and supplied SDK observation as historical candidate evidence, with zero successor inspection, navigation, rendering or publication.

#### Scenario: Omitted heads and historical competitors
- **WHEN** selected binding or root heads are absent, deleted, foreign, unlinked or bound elsewhere while ancestors, retained losers or ordinary Store heads contain a matching association
- **THEN** inspection remains explicitly unresolved or refuses, never substitutes that historical association and never interprets absence from the selected closure as an unclaimed or non-Buddy page.

#### Scenario: Invalid closure or changed selection and observation
- **WHEN** the selected closure is forked, ownership or chronology is inconsistent, the accepted selection is stale or foreign, or complete SDK observation scope/visit/input/order/current-page facts differ
- **THEN** the consumer refuses before any candidate or device action; matching UUIDs, origin strings and saved timestamps do not waive the mismatch or qualify native reuse.

### Requirement: Installed Reader role text and resident source target

Installed Reader SHALL store the verified interpreted question and generated answer as separate verbatim role texts and retain the normalized target on the original resident capture linked to those turns. The target SHALL identify the same captured document, page and overview used for analysis. Updating the capture to retain that target SHALL publish atomically with the interpreted user turn and SHALL preserve all original image descriptors and media. Ordinary continuation SHALL attach the existing historical images and expose the target on the matching overview association when available, under the existing turn eligibility and evidence checks.

#### Scenario: Reopen a conversation after an installed Reader question

- **WHEN** ordinary continuation reads a reopened conversation with a verified Reader interpretation and stored source target
- **THEN** eligible role text is presented without generated QA markers or duplicated question text, and the matching overview identifies the original capture, origin turn, source document and page, dimensions and normalized target.

#### Scenario: Open earlier history

- **WHEN** an earlier resident record lacks a structured target
- **THEN** its original text and image association remain readable and no target is synthesized from role text, a page heading or a new capture.

### Requirement: Installed Reader retains its recognized subject with the original overview

When ordinary installed Reader accepts a source subject, it SHALL retain it on the same resident capture as the normalized center and atomically publish both with the interpreted user turn. It SHALL preserve the role text, original document, page, viewport and image media. When ordinary continuation resolves eligible historical attachments, the subject SHALL appear only on its matching overview association.

#### Scenario: Resume with a stored selected subject

- **WHEN** ordinary continuation reopens a conversation after a Reader interpretation with a retained subject
- **THEN** the existing image association supplies the same subject, origin turn, document, page and center with the verified overview
- **AND** the question and answer remain separate role text

#### Scenario: Resume an earlier capture

- **WHEN** a capture was created with no subject description or explicit subject uncertainty
- **THEN** earlier image and center data remain readable and no subject is synthesized

### Requirement: The default installed Reader source remains the bound original page

Ordinary installed Reader SHALL use the freshly admitted original page for a handwritten source question. A typed continuation SHALL use the exact new turn, eligible conversation history and only a retained original capture that matches the bound original document and immediate-left page. Without eligible original evidence it SHALL remain source-less.

#### Scenario: An unrelated media link or indexed original is present

- **WHEN** an ordinary page-scoped request has a mapped or archived PDF, EPUB or notebook, or prior turns link unrelated media
- **THEN** Reader uses the eligible bound original and chronological turn text without reading unrelated media or expanding the request to the full document. Explicitly admitted PDF and EPUB research paths retain their own acquisition rules.

#### Scenario: A typed continuation has no eligible original capture

- **WHEN** a blank conversation or a stale or unmatched original capture leaves no eligible bound source
- **THEN** Reader uses the new request and eligible history and memory without substituting an original page.

Source: [archived source and ordinary scope controls](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/workflow/resident_source/tests/shared_source_submission.rs#L1283) and [bound and blank Reader controls](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/workflow/resident_source/tests/installed_reader_memory.rs#L220-L233).

### Requirement: Typed Reader input in a shared stock conversation

Buddy SHALL commit a deliberately submitted typed Reader question to its bound selected conversation before the editor clears input. Handoff SHALL use the original committed question once, with the prior selected history of that conversation, after verification of the cleared page. A reviewed Writer Save command SHALL remain separate.

#### Scenario: Refer to a prior answer

- **WHEN** the bound conversation contains the answer “4” and the user submits “double that” on its Buddy page
- **THEN** the prepared request includes “4” in prior history and “double that” once as the current question
- **AND** it requires no new handwriting recognition or page insertion

#### Scenario: The editor or selection changes

- **WHEN** the cleared scene does not belong to the submitted visit or the selected revision has changed
- **THEN** Buddy refuses the handoff and leaves the committed question in its original history

#### Scenario: Editor still shows the draft

- **WHEN** the first observation still includes the submitted draft and a later observation in the same visit matches the original conversation
- **THEN** the original submission stays pending until the matching observation prepares the request
- **AND** another observation cannot prepare the same request again

#### Scenario: Save a reviewed draft

- **WHEN** the submitted text is a recognized reviewed Save command
- **THEN** the Reader submission path declines it without publishing a Reader turn

### Requirement: Reply to a typed Reader question in a shared notebook

After the editor confirms a matching clear in the original visit and the page shows the submitted question, Buddy SHALL use the committed text and its selected conversation for one Reader answer, retaining the existing source association. It SHALL use the bound conversation page, without inserting a page or taking a fresh screenshot. It SHALL save the answer before presenting it and confirm display only after the matching edit is observed.

#### Scenario: Double a previous answer

- **WHEN** the editor confirms the matching clear during the original visit and Buddy verifies the saved question “double that” above the preceding answer “4”
- **THEN** the provider receives that question once with the prior exchange
- **AND** Buddy retains the reply “8” in the same conversation and presents the new question and answer above the previous exchange without repeating its subject heading

#### Scenario: Recent text no longer includes the original question

- **WHEN** the initial handwritten question has left the recent text history and its source is still bound to the selected conversation
- **THEN** Buddy can send the latest eligible capture of that source page with the recent turns without expanding that history or capturing the conversation page

#### Scenario: Selection changes

- **WHEN** the selected document, committed request or conversation binding has changed before handoff
- **THEN** the old submission cannot send a request against the replacement selection
- **AND** a result from an obsolete selection cannot overwrite the new history

#### Scenario: Page becomes unavailable

- **WHEN** the answer has been saved but the bound page cannot confirm the edit
- **THEN** Buddy preserves the answer without claiming display or writing to an unrelated page

### Requirement: Continue an installed shared Reader exchange with the editor

When the editor shortcut is enabled and the installed shared Reader confirms its answer on a bound page, Buddy SHALL listen for the next explicit typed Reader question there. It SHALL retain that edit under the current shared conversation before clearing it, verify the matching clear in the same visit, and use the selected history and original source without another handwritten gesture.

#### Scenario: Continue the saved exchange

- **WHEN** the shared Reader saves 4 and the user submits “double that” on the same conversation page
- **THEN** Buddy SHALL present the new question, pass it once with the original exchange, and save the answer before presenting it above the previous reply
- **AND** the verified page SHALL support another explicit Submit without a second insertion

#### Scenario: The edit is no longer current

- **WHEN** the selected revision, page, visit or transcript no longer matches the edit at handoff
- **THEN** Buddy SHALL decline the affected operation without moving the request to another conversation
- **AND** a save alone, an ordinary edit or a reviewed Writer Save command SHALL NOT start a Reader answer

### Requirement: Resume the installed shared editor on return

When the optional shortcut is enabled, Buddy SHALL allow a typed follow-up on returning to a locally confirmed shared Reader answer with no changes outside the input line in the same tablet editor. It SHALL use the current visit for the new edit and the existing conversation for context.

#### Scenario: Reopen a saved shared answer

- **WHEN** the user returns to the saved answer page or restarts Buddy with that page open
- **THEN** the next explicit Submit SHALL continue its shared conversation without repeating the source gesture
- **AND** navigation or a save alone SHALL NOT send text or change the page

#### Scenario: Reopen an unsent follow-up

- **WHEN** an edit on the blank line below the title is saved with the answer or later, and the user returns to that shared page in the same editor session
- **THEN** Buddy SHALL restore the listener if it can match the rest of the page to the latest locally completed answer in the current shared conversation
- **AND** the editor SHALL preserve the draft until the user explicitly submits it, including any further edits
- **AND** the next Submit SHALL retain only the new input under the current visit before clearing it

#### Scenario: The previous answer no longer matches

- **WHEN** the page outside the input line no longer matches the saved answer, or the selected conversation changes before submission
- **THEN** Buddy SHALL leave the edit in place without sending it to a different conversation

### Requirement: Interrupt an installed shared Reader reply with another Submit

During generation on the current shared Reader question, Buddy SHALL listen for an explicit Submit through the enabled editor shortcut. Only the live owner of the saved question may accept that edit against its exact shared selection and conversation. A pending question alone SHALL NOT authorize an idle submission.

#### Scenario: Add a second instruction before the first answer

- **WHEN** the user submits another Reader message on the displayed question before the model finishes
- **THEN** Buddy SHALL retain both messages in order, cancel and join the superseded request, and send one replacement after the matching clear
- **AND** the new request SHALL use the original bound source and prior messages without a fabricated or late answer

#### Scenario: The shared question is no longer current

- **WHEN** the selection, conversation, question, visit or saved baseline differs from the active request
- **THEN** Buddy SHALL NOT clear or send a replacement based on that stale edit
- **AND** neither a save alone nor a Writer Save command SHALL supersede the Reader

### Requirement: Draft and refine notes from shared typed conversation turns

In the installed shared editor Buddy SHALL use the existing bound conversation for typed Reader questions and requests to draft or refine a note. Each submission SHALL appear once as written. The selected draft SHALL retain the source and conversation needed for a later explicit Save.

#### Scenario: Turn an answer into a note

- **WHEN** the user submits a request to turn an explanation into a note after a Reader answer and Writer is enabled
- **THEN** Writer SHALL use the original typed message, relevant conversation history and bound source without starting a new conversation or asking the user to resubmit
- **AND** Buddy SHALL display the draft under the new request above earlier exchanges without exporting it

#### Scenario: Refine the visible draft and continue

- **WHEN** the user requests a revision to an identified current draft
- **THEN** Buddy SHALL revise that draft in the same conversation and preserve the earlier exchange
- **AND** Buddy SHALL allow a Reader question about the revision or a separate deliberate Save of that revision

#### Scenario: No valid draft action

- **WHEN** the relevant module is disabled or a requested refinement has no identifiable current draft
- **THEN** Buddy SHALL explain the limitation or request clarification without creating or exporting a note
- **AND** a superseded request SHALL NOT write a late response over the newer exchange

### Requirement: Continue a shared conversation after a failed typed reply

When a submitted shared editor request fails at the provider or returns an invalid response, Buddy SHALL retain the exact typed question and a short failure reply together in the conversation if that question is still current. Buddy SHALL show the reply only on the verified question page.

#### Scenario: Ask again after a failure

- **WHEN** the model cannot answer a submitted follow-up and Buddy confirms the failure reply was saved on the same page
- **THEN** the user SHALL be able to submit another message in that conversation with the original source and earlier answers
- **AND** Buddy SHALL NOT send the failed request again, treat the failure message as model context or expose provider details

#### Scenario: A failure cannot claim a different request

- **WHEN** dispatch was refused, a new submission replaced the request, or an interruption ended the operation
- **THEN** Buddy SHALL NOT record a provider failure for that refusal, replacement or interruption
- **AND** a changed page or unconfirmed save SHALL NOT authorize a new edit from the old question

### Requirement: Use Writer in the shared editor with Reader disabled

Buddy SHALL allow a qualified installed editor to start and accept typed Writer requests in an existing bound shared conversation when current effective settings enable Writer and disable Reader. It SHALL check the shared document, settings, editor and service ownership before use. It SHALL refuse stale submissions and deny both modules when both are disabled.

#### Scenario: Draft and revise with only Writer enabled

- **WHEN** a user submits a note request and later a revision in an existing bound shared editor with only Writer enabled
- **THEN** Buddy SHALL retain each message once, draft and revise in that conversation and preserve the selected source
- **AND** neither request SHALL authorize a save to an external destination

#### Scenario: Reading stays disabled

- **WHEN** a user submits a reading question in that editor
- **THEN** Buddy SHALL keep the request and explain that Reader is off without generating or publishing a Reader answer or starting research
- **AND** Writer enablement alone SHALL NOT authorize a Reader release, new Reader capture or Reader-only startup

### Requirement: Submit queued while a shared Reader answer is being saved

When the active shared Reader has just stored a generated answer and has yet to claim its page output, Buddy SHALL check the existing question listener for a queued Submit. It SHALL accept that text once as a new message only for the same live question, editor visit, binding and exact answer publication. The prior answer SHALL remain available as unconfirmed context. No part of this transition authorizes editing a previous turn or enrolling handwriting examples.

#### Scenario: A follow-up refers to the answer that just arrived

- **WHEN** Reader has retained “8” and an explicit “double that” is waiting on the same question before output begins
- **THEN** Buddy retains the follow-up once, includes “8” in its context and keeps the original source
- **AND** the earlier answer does not write over the new submission or gain a display confirmation.

#### Scenario: An old offer arrives after the document has changed

- **WHEN** the visit, page, selection or answer differs, or output has already been claimed
- **THEN** the old question cannot clear the draft or send a follow-up.

### Requirement: Submit queued while a Local Reader answer is being saved

When the installed Local Reader saves a generated answer to a typed or handwritten question, Buddy SHALL check the existing question listener for a queued Submit before claiming the answer's page write. For handwriting, this applies only when the exact question has already been saved on the bound page and its listener is already active. Buddy SHALL accept the new text once, only against the same saved question, live editor visit, current binding and root of that exact answer publication. The generated answer SHALL remain in conversation context with delivery unconfirmed. Buddy SHALL use the existing listener without adding another subscription or wait. The post-publication check SHALL preserve the existing handling of Submit during provider progress, failure and cancellation.

#### Scenario: A second typed message arrives during answer publication

- **WHEN** Local Reader has stored a generated answer and an explicit Submit is queued on that question before page output starts
- **THEN** Buddy SHALL retain the new message once and send it only after confirming the exact draft clear
- **AND** the next request SHALL retain the original bound source and include the earlier answer as unconfirmed context
- **AND** Buddy SHALL suppress the earlier answer's page write.

#### Scenario: A follow-up refers to an answer to a handwritten question

- **WHEN** Local Reader stores “4” as the answer to the saved handwritten question and “double that” is queued on the existing listener before page output starts
- **THEN** Buddy SHALL retain the follow-up once on the same binding and visit and clear only its confirmed draft
- **AND** the follow-up SHALL receive “4” as conversation context with delivery unconfirmed, and the earlier answer SHALL remain off the page.

#### Scenario: A queued Submit is stale

- **WHEN** the live visit, binding, saved question or answer root differs, or page output has already begun
- **THEN** the old listener SHALL NOT authorize clearing the draft, sending a follow-up or writing to a different page.
