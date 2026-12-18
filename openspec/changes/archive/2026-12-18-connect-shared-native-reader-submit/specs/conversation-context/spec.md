## ADDED Requirements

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
