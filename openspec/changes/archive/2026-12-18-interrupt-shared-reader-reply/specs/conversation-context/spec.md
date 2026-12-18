## ADDED Requirements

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
