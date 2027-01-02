## ADDED Requirements

### Requirement: Save a complete Shared notebook on explicit request

When the user explicitly requests a whole-notebook save in Shared mode, Writer SHALL use only the current complete draft, its matching source archive and generation plan. It SHALL use the existing export journal and confirm that the original pages still match before sending.

#### Scenario: Update or create a separate note

- **WHEN** the user asks to save the whole notebook and its original pages still match
- **THEN** Writer SHALL use the existing notebook association unless the request explicitly asks for a separate note
- **AND** Writer SHALL report the verified result or uncertainty with the saved draft

#### Scenario: No destination access

- **WHEN** the complete draft is ready but the destination cannot be opened
- **THEN** Writer SHALL retain the draft, report that the destination is unavailable and leave the export unsent
