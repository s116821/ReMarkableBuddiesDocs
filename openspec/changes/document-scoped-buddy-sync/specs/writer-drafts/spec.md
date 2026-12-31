## ADDED Requirements

### Requirement: Revise a Shared whole-notebook draft on its conversation page

Shared Writer SHALL let the user refine a saved whole-notebook draft from its bound reply field without repeating capture or requesting export.

#### Scenario: Revise the most recent notebook draft

- **WHEN** the user submits a refinement after a displayed whole-notebook draft or its saved-history notice
- **THEN** use the original notebook archive and prior draft, preserve the submitted message once and show the new note above the earlier exchange
- **AND** require a separate Save decision for the revised draft

#### Scenario: Ask again after a notebook revision fails

- **WHEN** the user submits a new refinement above a confirmed revision failure and the draft referenced by that request is still current
- **THEN** Writer SHALL use that exact draft and notebook archive for the new message
- **AND** the failure alone SHALL NOT trigger a retry, enable Save or select a draft from a different request

#### Scenario: The saved selection changes

- **WHEN** the submitted revision no longer points to the current selected notebook and draft
- **THEN** do not use the stale request to publish a revision or update the page

### Requirement: Continue from a saved draft that exceeds the display limit

With typed Submit enabled in the installed Shared editor, Buddy SHALL let the user continue a conversation after the editor confirms the short saved-history notice in place of a full Writer draft.

#### Scenario: Ask for a shorter note

- **WHEN** a handwritten or typed request produces a draft too large to display
- **THEN** keep the full Markdown and allow a new message on the same page, including after reopening with an unsent edit
- **AND** use the exact retained draft for a supported refinement, counting only the surrounding messages against the Writer history allowance while preserving the overall request limits

#### Scenario: Save after seeing only a notice

- **WHEN** the latest Writer result on the page is a saved-history notice
- **THEN** a later Save command SHALL NOT export the undisplayed draft or an older visible draft
- **AND** a changed result, page binding or earlier transcript SHALL invalidate the saved input line

### Requirement: Continue a Shared conversation after a failed draft

In the installed editor with typed Submit enabled, a saved Writer failure SHALL leave the input line available for an explicit new message on the same Buddy page, including after returning to the notebook.

#### Scenario: Continue above a saved error

- **WHEN** Writer shows a page, circled or whole-notebook generation failure and the editor confirms the saved text
- **THEN** preserve any unsent text above the failure and earlier exchanges
- **AND** allow a fresh Submit from the matching conversation without automatically retrying the failed request
- **AND** use the failed request's own page capture for a page or circled request, allowing conversation alone after a notebook failure when no matching capture exists

#### Scenario: A notice is the most recent reply

- **WHEN** the saved page shows a Writer failure above an older draft
- **THEN** the failure SHALL NOT authorize saving the older draft
- **AND** a changed history, binding or failed result SHALL invalidate that saved input boundary

### Requirement: Explain a failed handwritten draft on its conversation page

Writer SHALL use the bound conversation page for a short failure reply when generation fails for a page, circled selection or whole notebook.

#### Scenario: The provider fails or returns an unusable draft

- **WHEN** the failure is newly recorded for the current request and the conversation page is still writable
- **THEN** show the request and a concise explanation under the heading, above older exchanges
- **AND** if the request cannot be displayed, show just the explanation when it fits
- **AND** omit provider details and draft actions, even when the user asked to save the result

#### Scenario: Ownership changes before delivery

- **WHEN** the request is canceled, publication is uncertain, or the page or selection no longer matches
- **THEN** do not write a failure reply to a different turn or page

### Requirement: Generate a draft from a complete Shared notebook

An explicit handwritten whole-notebook draft request SHALL use the existing bound conversation and all verified original pages in order. Ordinary questions SHALL keep their existing source scope.

#### Scenario: Conversation opens in the middle of the notebook

- **WHEN** Writer recognizes an explicit whole-notebook draft request after opening a new or existing Shared conversation
- **THEN** it SHALL use the captured source page with the verified post-opening order and exclude all verified Buddy pages
- **AND** one authored request and the complete normalized source SHALL support the resulting draft in the same conversation without an automatic export

#### Scenario: The requested notebook cannot be read completely

- **WHEN** the selected document changes, page ownership is unresolved, or an original cannot be read
- **THEN** Writer SHALL NOT silently produce a partial or current-page note
- **AND** when an original cannot be acquired and the bound page remains writable, Writer SHALL explain that no note was made

### Requirement: Present the selected current-page Writer draft on its new conversation page

When the installed shared Reader gesture opens and binds a new Buddy page and recognizes a WriterCurrentPage request, Writer SHALL present the exact interpreted request and the display projection of its own Generated draft on that bound page under the existing heading. The display SHALL use the ordinary Writer's newest-exchange presentation and preserve the authoritative Markdown and source reference in the selected Store. It SHALL preserve the original release, exact generated revision and fresh bound-page custody through output. This action SHALL create no export or additional generation. If the full display cannot fit the verified page limits but a bounded status can be written safely, it SHALL show `Full draft saved in Buddy history.` and preserve the complete Markdown for later viewing.

#### Scenario: Newly opened selected Writer conversation

- **WHEN** the normal lower-right release opens a new authoritative conversation page, the current-page Writer request is interpreted, and its selected draft is generated
- **THEN** the same page displays that request and the matching draft once, while reopened selected history retains the exact original Markdown and source
- **AND** the output matches the ordinary Writer display projection of that exchange, including any applicable prepared About line

#### Scenario: The draft exceeds the display limit

- **WHEN** the complete draft is saved and the newly bound page remains safely writable, but the ordinary display projection exceeds its verified limits
- **THEN** Writer shows the fixed saved-history notice once and retains the complete Markdown

#### Scenario: Generated draft without safe page output

- **WHEN** the generated revision or selected binding changes, the page is edited or no longer foreground, or safe rendering and readback cannot be established
- **THEN** Writer preserves the stored draft and any user edit, applies no new output to another page, and makes no delivery claim without verification
- **AND** restart or uncertain output grants no replay, additional page insertion, generation, or export

#### Scenario: Existing conversation page requires a prepend

- **WHEN** the target is an existing conversation page whose newest-first display requires a supported prepend
- **THEN** this new-page path grants no permission to append, overwrite, or rebuild that page
