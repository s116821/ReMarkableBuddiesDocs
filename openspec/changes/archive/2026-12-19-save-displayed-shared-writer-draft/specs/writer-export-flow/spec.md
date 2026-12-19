## ADDED Requirements

### Requirement: Save a displayed shared Writer draft from the installed editor

After presenting a full current-page Writer draft in a shared conversation, Buddy SHALL accept a deliberate reviewed Save through the enabled editor on that page. It SHALL retain the exact command before clearing the input and require the same verified draft after clearing. Only the existing shared export owner may send the selected draft to the configured destination.

#### Scenario: Save the draft and continue

- **WHEN** the user submits “save that note” above the verified draft and the shared Worker acknowledges the admitted revision
- **THEN** Buddy SHALL offer the existing note and correlation to the destination once, without asking the model to regenerate it
- **AND** Buddy SHALL report the actual outcome on the unchanged page and allow a further Reader question in that conversation

#### Scenario: Leave after submitting

- **WHEN** the editor has verified the cleared page and the user navigates elsewhere while the export is in flight
- **THEN** Buddy SHALL keep the original note and destination and SHALL NOT type feedback on the newly opened page

#### Scenario: No authority to send

- **WHEN** the draft is only a notice, the visit changes before the editor verifies the cleared page, the selected draft changes before export, the editor cannot confirm clearing, or the command was already consumed
- **THEN** Buddy SHALL NOT send that command to the destination
- **AND** ordinary typing, page saves and reopening a conversation SHALL NOT repeat an export
