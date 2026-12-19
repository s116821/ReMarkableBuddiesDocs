## MODIFIED Requirements

### Requirement: Resume the installed shared editor on return

When the optional shortcut is enabled, Buddy SHALL allow a typed follow-up on returning to a locally confirmed shared Reader answer with no changes outside the input line in the same tablet editor. It SHALL use the current visit for the new edit and the existing conversation for context.

#### Scenario: Reopen a saved shared answer

- **WHEN** the user returns to the saved answer page or restarts Buddy with that page open
- **THEN** the next explicit Submit SHALL continue its shared conversation without repeating the source gesture
- **AND** navigation or a save alone SHALL NOT send text or change the page

#### Scenario: Reopen an unsent follow-up

- **WHEN** an edit on the blank line below the title is saved with the answer or later, and the user returns to that shared page in the same editor session
- **THEN** Buddy SHALL restore the listener if it can match the rest of the page to the latest locally completed answer in the current shared conversation
- **AND** the editor SHALL preserve the draft until the user explicitly submits it, including any further edits
- **AND** the next Submit SHALL retain only the new input under the current visit before clearing it

#### Scenario: The previous answer no longer matches

- **WHEN** the page outside the input line no longer matches the saved answer, or the selected conversation changes before submission
- **THEN** Buddy SHALL leave the edit in place without sending it to a different conversation
