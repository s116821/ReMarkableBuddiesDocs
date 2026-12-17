## ADDED Requirements

### Requirement: Typed Reader input in a shared stock conversation

Buddy SHALL commit a deliberately submitted typed Reader question to its bound selected conversation before the editor clears input. Handoff SHALL use the original committed question once, with the prior selected history of that conversation, after verification of the cleared page. A reviewed Writer Save command SHALL remain separate.

#### Scenario: Refer to a prior answer

- **WHEN** the bound conversation contains the answer “4” and the user submits “double that” on its Buddy page
- **THEN** the prepared request includes “4” in prior history and “double that” once as the current question
- **AND** it requires no new handwriting recognition or page insertion

#### Scenario: The editor or selection changes

- **WHEN** the cleared scene does not belong to the submitted visit or the selected revision has changed
- **THEN** Buddy refuses the handoff and leaves the committed question in its original history

#### Scenario: Save a reviewed draft

- **WHEN** the submitted text is a recognized reviewed Save command
- **THEN** the Reader submission path declines it without publishing a Reader turn
