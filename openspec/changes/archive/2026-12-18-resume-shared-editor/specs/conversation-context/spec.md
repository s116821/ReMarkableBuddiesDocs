## ADDED Requirements

### Requirement: Resume the installed shared editor on return

When the optional shortcut is enabled, Buddy SHALL allow a typed follow-up on returning to the unchanged, locally confirmed shared Reader answer in the same tablet editor. It SHALL use the current visit for the new edit and the existing conversation for context.

#### Scenario: Reopen a saved shared answer

- **WHEN** the user returns to the saved answer page or restarts Buddy with that page open
- **THEN** the next explicit Submit SHALL continue its shared conversation without repeating the source gesture
- **AND** navigation or a save alone SHALL NOT send text or change the page

#### Scenario: The previous answer no longer matches

- **WHEN** the visible page no longer matches the saved answer, or the selected conversation changes before submission
- **THEN** Buddy SHALL leave the edit in place without sending it to a different conversation
