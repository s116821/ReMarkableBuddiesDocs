## ADDED Requirements

### Requirement: Ordinary installed Reader interprets handwritten source input once

An ordinary non-destructive installed question SHALL obtain the usable request, selected subject and internet intent in one interpretation of the retained original capture. On shared input the same interpretation SHALL select Reader. The ordinary path SHALL open or reuse the bound conversation before interpretation and use the admitted request for one answer request. It SHALL preserve the original capture and ink and honor the existing research policy. It SHALL require neither a second transcription nor exact punctuation on this path. Routes that require independent agreement SHALL retain their existing checks. Ordinary interpretation grants no source effect or export authority.

#### Scenario: A question refers to a separate circled equation

- **WHEN** an ordinary installed submission asks about a visible circled or highlighted subject
- **THEN** the answer uses the question and subject from the same interpretation with the retained original capture and bound conversation. Reader-only mode needs no separate Writer routing call.

#### Scenario: A readable question lacks a usable target

- **WHEN** recognition retains a readable question with its own mark but the selection is missing or ambiguous
- **THEN** the open conversation retains the original capture and question and offers clarification without a separate answer request or source effect.

Source: [installed interpretation](https://github.com/s116821/ReMarkableBuddies/pull/330) and [page-first admission](https://github.com/s116821/ReMarkableBuddiesDocs/pull/251).

## MODIFIED Requirements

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
