## ADDED Requirements

### Requirement: Save a displayed shared Writer draft from the installed editor

After presenting a full current-page Writer draft in a shared conversation, Buddy SHALL accept a deliberate reviewed Save through the enabled editor on that page. It SHALL retain the exact command before clearing the input and require the same verified draft after clearing. Only the existing shared export owner may send the selected draft to the configured destination.

#### Scenario: Save the draft and continue

- **WHEN** the user submits “save that note” above the verified draft and the shared Worker acknowledges the admitted revision
- **THEN** Buddy SHALL offer the existing note and correlation to the destination once, without asking the model to regenerate it
- **AND** Buddy SHALL report the actual outcome on the unchanged page and allow a further Reader question in that conversation

#### Scenario: No authority to send

- **WHEN** the draft is only a notice, the visit or selected draft changes, the editor cannot confirm clearing, or the command was already consumed
- **THEN** Buddy SHALL NOT send that command to the destination
- **AND** ordinary typing, page saves and reopening a conversation SHALL NOT repeat an export
