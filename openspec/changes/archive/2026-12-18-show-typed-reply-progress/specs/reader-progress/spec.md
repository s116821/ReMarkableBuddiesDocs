## ADDED Requirements

### Requirement: Keep Submit available during typed reply progress

On the installed editor route with the shortcut enabled, Buddy SHALL offer temporary heading feedback when it arms the next Submit after showing a typed question during Reader generation. It SHALL use the same draft subscription without another request, timer, document edit or status acknowledgement.

#### Scenario: Waiting for an answer on the conversation page

- **WHEN** the displayed typed question has a current draft binding and there is room beside the heading
- **THEN** the editor offers Working… while remaining available for another explicit Submit
- **AND** an idle draft subscription shows no pending label

#### Scenario: Editing or finishing a turn

- **WHEN** the user edits the field, submits the next question, leaves the page or the request finishes
- **THEN** temporary feedback retires without becoming part of the draft or exchange
- **AND** inability to display the label alone does not interrupt the listener, provider or reply
