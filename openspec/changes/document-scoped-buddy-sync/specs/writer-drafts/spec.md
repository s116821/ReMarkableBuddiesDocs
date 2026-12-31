## ADDED Requirements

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
