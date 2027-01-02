## ADDED Requirements

### Requirement: Blank conversations in shared stock notebooks

The shared stock Reader SHALL accept the existing released three-contact hold
on the admitted notebook without creating a user turn, invoking a model or
exporting a note. The corner hold SHALL continue to submit handwriting.

#### Scenario: Reopen a shared conversation

- **WHEN** the selected page is already a compatible Buddy page or its immediate successor is the conversation bound to this source
- **THEN** Buddy leaves the current conversation open or selects that successor
- **AND** it preserves existing text, ink, drafts, history and the page binding without typing or inserting anything

#### Scenario: Start at the end of a shared notebook

- **WHEN** the source is the last page of the admitted notebook and has no current conversation
- **THEN** Buddy prepares output before requesting one append, even if the source has no saved ink file
- **AND** it verifies the new adjacent selection and blank destination, publishes one shared binding and writes only the conversation heading and empty input area
- **AND** the service verifies the saved heading on that page without inventing an exchange

#### Scenario: The shared target cannot be established

- **WHEN** the selection is stale, the next page belongs to another source, an ordinary page occupies the next position without native insertion support, or a prior opening remains unresolved
- **THEN** Buddy neither repurposes an existing page nor dispatches the request as a handwritten question

#### Scenario: A new question after interrupted title output

- **WHEN** a blank start bound the page but its heading never appeared
- **AND** a later handwritten question opens that same conversation with no previous turns and the original empty scene unchanged
- **AND** if the scene file was absent and remains absent, the original session and complete page order still match
- **THEN** the new question may supply its own heading using the current page and revision checks
- **AND** a repeated blank gesture alone never replays the earlier write
