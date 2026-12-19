## ADDED Requirements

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
