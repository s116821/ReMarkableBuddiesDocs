# reader-analysis

## Purpose

Describe the implemented reader analysis contracts, initially baselined from v0.1.4. Known gaps are explicit and require a later change delta to alter.

## Requirements

### Requirement: Current-page answer proposal
On paths using this proposal format, each iteration SHALL capture the current page and send an overview plus three detail strips with ANALYSIS_PROMPT. The ordinary installed handwritten path SHALL use the retained original capture under its one-interpretation requirement. The prompt SHALL ask for one readable handwritten question associated with a closed outline or deliberate highlighted passage, distinguish handwriting from typeset text and user selection from printed shading, allow surrounding context/general knowledge, preserve paper-specific values, and request plain ASCII output. Highlights SHALL NOT require a surrounding closed outline. Missing selections or ambiguous question-to-selection association SHALL request abstention. SELECTION_CENTER SHALL replace OUTLINE_BOX and identify the approximate center of the selected outlined/highlighted content in the full-page overview's 768 by 1024 pixel coordinate frame, excluding question and detail-strip coordinates. Selection interpretation remains model-based rather than independently proven from pixels. Source: src/workflow/orchestrator.rs analyze_and_answer/ANALYSIS_PROMPT.

#### Scenario: No readable question
- **WHEN** the response begins with NONE ignoring case and outer whitespace
- **THEN** the proposal is declined and the workflow records a non-ink Selection diagnostic. No answer or further navigation follows from that proposal.

#### Scenario: Highlighted concept
- **WHEN** a readable handwritten question clearly refers to a deliberate highlighted passage without a closed outline
- **THEN** the prompt permits an answer about that selected concept using the same format and independent question verification as a circled selection.

#### Scenario: Closed-outline compatibility
- **WHEN** the question clearly refers to content within a closed outline
- **THEN** the existing selection remains accepted under the same question-verification and answer-placement rules.

#### Scenario: Absent or ambiguous selection
- **WHEN** the page has a question but no clear user highlight/closed outline, only printed gray shading or an X, or an unclear association among selected topics
- **THEN** the prompt requests NONE rather than inventing a selected concept.

#### Scenario: Highlight without readable question
- **WHEN** highlighted content has no question or essential handwritten words are illegible or ambiguous
- **THEN** the prompt requests NONE and does not substitute a passage summary for the missing question.

### Requirement: Structured proposal parsing
The parser SHALL require a first --- separator, an ANSWER: body prefix and nonempty, non-NONE question/answer values. It SHALL retain the question-box parsing gate and require exactly one SELECTION_CENTER field with two finite numbers inside the inclusive overview canvas. It SHALL normalize x by overview width and y by overview height, preserve the complete answer after the first separator, and not independently prove a selection exists from pixels. Source: src/workflow/orchestrator.rs parse_analysis_response/parse_bounding_box.

#### Scenario: Malformed response
- **WHEN** required fields are absent, empty or explicitly NONE
- **THEN** no answer is rendered.

#### Scenario: Question bounds gate
- **WHEN** a proposal lacks a parsed question box, has Y outside 0..1024 or nonpositive height
- **THEN** independent verification declines it.
- **AND** question X/width remain outside the existing transcription gate; selected-content center validation is independently required before output.

#### Scenario: Invalid selection center
- **WHEN** SELECTION_CENTER is missing, duplicated, malformed, non-finite or outside the overview canvas
- **THEN** the proposal is declined before verification. Reader neither guesses a center nor publishes an answer from the invalid proposal.

#### Scenario: Device-independent center
- **WHEN** the selected-content center is (384, 512) in the full-page overview
- **THEN** its normalized center is (0.5, 0.5) regardless of native screen resolution.

### Requirement: Independent transcription agreement
On paths that use independent transcription, the system SHALL clear model content and request transcription from the retained source overview/detail images without the proposed question or answer. Publishing the proposed answer SHALL require a nonempty TRANSCRIPTION: value that agrees after normalization. Verification provider errors SHALL decline the proposal using the provider failure code, distinct from the transcription-disagreement code. Device/input cancellation errors SHALL propagate and prevent answer output. The [answer-page contract](../reader-answer-pages/spec.md) defines when the installed gesture opens the conversation.

#### Scenario: Harmless variation
- **WHEN** case, question punctuation or spacing around operators differs
- **THEN** equivalent normalized text can agree.

#### Scenario: Meaningful disagreement
- **WHEN** operators, numeric separators, grouping or word boundaries differ, or transcription is NONE/missing
- **THEN** verification fails and a non-ink Transcription diagnostic is recorded without writing the proposed answer.
- **AND** agreement remains a comparison check rather than proof of semantic correctness.

#### Scenario: Device failure during verification
- **WHEN** a non-mutating input/cancellation callback fails during the independent verification wait
- **THEN** the iteration reports that error without source feedback rather than treating it as a successful question decline.

#### Scenario: Unavailable verification
- **WHEN** the verification provider fails or times out
- **THEN** no answer is written and a non-ink Provider diagnostic is recorded, rather than claiming transcription disagreement.

### Requirement: Model request contract

The OpenAI implementation SHALL send one user message containing accumulated multimodal content to base_url/v1/chat/completions with bearer authentication and max_completion_tokens 4000. Images SHALL use high detail. It SHALL extract choices[0].message.content as text. Production requests SHALL have a 90-second global timeout; explicit development timeouts SHALL remain honored. During progress-aware calls only HTTP work SHALL run off the workflow thread; progress callbacks SHALL run on the caller thread and stop when complete or failed. Source: src/llm/mod.rs; src/llm/openai.rs execute/execute_with_progress.

#### Scenario: Successful recognized question
- **WHEN** proposal and independent verification both run successfully
- **THEN** two separate model requests occur with no shared conversation history beyond separately supplied current-page images.

#### Scenario: API failure boundary
- **WHEN** the proposal HTTP request fails
- **THEN** the error propagates to the caller rather than becoming a normal NONE response.
- **AND** malformed, unreadable or missing-content responses return errors without panicking; automatic retries are not added.

#### Scenario: Timeout and callback failure
- **WHEN** a provider exceeds its configured timeout or a progress callback fails
- **THEN** no response is rendered as an answer, further progress callbacks stop, and the bounded worker completes without device access before the call returns an error.

### Requirement: Development transport ownership
Development transport SHALL compile only for explicit tests and the opt-in
retained-store harness. The installed selected backend SHALL refuse requests
and effects without a qualified producer.

#### Scenario: Installed selected request refuses
- **WHEN** the installed refusing backend is asked to process acknowledged prepared input
- **THEN** it SHALL refuse before any model call, publication or device effect.

### Requirement: Selected request and draft publication
Selected interpretation and Generated drafts SHALL use canonical selected
admission, exact acknowledged root/user references and preserved evidence.
Failed publication SHALL stop without an ordinary write or later effect.
An acknowledged Generated draft SHALL leave Pending, settlement and native
output unavailable.

#### Scenario: Draft acknowledgment lost before retry
- **WHEN** the same operation and original input are retried after an acknowledged selected draft publication
- **THEN** the original receipt and pins SHALL be recovered before stale-head checks. The selected history SHALL contain one draft and no new live authority.

#### Scenario: Prepared preferences retain currentness
- **WHEN** a prepared request uses a personalization preference and the selected view changes during that model call
- **THEN** the changed selection SHALL refuse Generated publication. Unsupported or foreign subject-memory providers SHALL refuse before query or model work. An explicitly compatible selected Provider MAY enrich only through the sealed selected-memory path and joined publication; it SHALL NOT bypass currentness or grant native authority.

### Requirement: Composed selected memory publication
Compatible selected subject memory and selected Reader draft publication SHALL use
one canonical ordered admission set, preserving original payload/token/raw-head
and budget seals. The writer SHALL NOT reacquire an already-held participating
gate. Unsupported or foreign providers SHALL refuse before model/publication.

#### Scenario: Memory and Reader share a document key
- **WHEN** the same selected document scope participates in both the memory view and Reader draft
- **THEN** its gate is held once with the complete ordered set, both inputs are revalidated, and the guarded draft publishes without duplicate gate acquisition or new native authority.

#### Scenario: Selected resident historical evidence
- **WHEN** the selected prepared request references a complete resident historical capture and compatible selected memory
- **THEN** the exact saved overview and detail images are reused, source ownership and required media are checked before text publication, and the enriched draft uses the shared admission without granting native output authority; replacement or failed writes publish no draft.

### Requirement: Installed Reader recognizes source subject separately

The ordinary installed Reader proposal SHALL request a short optional description of the selected source in its existing first provider request. The description SHALL be separate from the handwritten question, answer and normalized center. The independent transcription request SHALL continue to receive only its normal inputs. Subject availability SHALL NOT trigger another model request.

#### Scenario: Handwritten question refers to circled content

- **WHEN** a verified handwritten question refers to a visible circled or highlighted subject
- **THEN** Reader retains the question as written and accepts a single bounded description from the same proposal for the marked source

#### Scenario: Literal separator text in the proposal

- **WHEN** the optional subject line contains literal `---`
- **THEN** Reader keeps the literal characters in the subject and uses the first answer separator outside that field
- **AND** existing proposals without the field and literal markers in the answer keep their established meaning

#### Scenario: Subject is explicitly uncertain

- **WHEN** a structurally valid proposal returns a single explicit subject abstention and the handwritten question passes verification
- **THEN** Reader exposes a neutral uncertainty status to the fresh exchange renderer and retains no subject text

#### Scenario: Subject is unavailable

- **WHEN** the proposal omits or duplicates the subject field or offers an invalid value
- **THEN** Reader omits the subject and applies its existing question verification and answer rules
- **AND** it does not substitute the question, answer, center or a later capture for the subject

### Requirement: Ordinary installed Reader interprets handwritten source input once

An ordinary non-destructive installed question SHALL obtain the usable request, selected subject and internet intent in one interpretation of the retained original capture. On shared input the same interpretation SHALL select Reader. The ordinary path SHALL open or reuse the bound conversation before interpretation and use the admitted request for one answer request. It SHALL preserve the original capture and ink and honor the existing research policy. It SHALL require neither a second transcription nor exact punctuation on this path. Routes that require independent agreement SHALL retain their existing checks. Ordinary interpretation grants no source effect or export authority.

#### Scenario: A question refers to a separate circled equation

- **WHEN** an ordinary installed submission asks about a visible circled or highlighted subject
- **THEN** the answer uses the question and subject from the same interpretation with the retained original capture and bound conversation. Reader-only mode needs no separate Writer routing call.

#### Scenario: A readable question lacks a usable target

- **WHEN** recognition retains a readable question with its own mark but the selection is missing or ambiguous
- **THEN** the open conversation retains the original capture and question and offers clarification without a separate answer request or source effect.

Source: [installed interpretation](https://github.com/s116821/ReMarkableBuddies/pull/330) and [page-first admission](https://github.com/s116821/ReMarkableBuddiesDocs/pull/251).
