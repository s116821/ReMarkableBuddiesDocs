## ADDED Requirements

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
