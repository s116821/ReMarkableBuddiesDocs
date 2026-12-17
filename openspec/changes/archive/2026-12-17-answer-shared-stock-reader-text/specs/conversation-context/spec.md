## ADDED Requirements

### Requirement: Reply to a typed Reader question in a shared notebook

After the editor confirms a matching clear in the original visit and the page shows the submitted question, Buddy SHALL use the committed text and its selected conversation for one Reader answer, retaining the existing source association. It SHALL use the bound conversation page, without inserting a page or taking a fresh screenshot. It SHALL save the answer before presenting it and confirm display only after the matching edit is observed.

#### Scenario: Double a previous answer

- **WHEN** the editor confirms the matching clear during the original visit and Buddy verifies the saved question “double that” above the preceding answer “4”
- **THEN** the provider receives that question once with the prior exchange
- **AND** Buddy retains the reply “8” in the same conversation and presents the new question and answer above the previous exchange without repeating its subject heading

#### Scenario: Recent text no longer includes the original question

- **WHEN** the initial handwritten question has left the recent text history and its source is still bound to the selected conversation
- **THEN** Buddy can send the latest eligible capture of that source page with the recent turns without expanding that history or capturing the conversation page

#### Scenario: Selection changes

- **WHEN** the selected document, committed request or conversation binding has changed before handoff
- **THEN** the old submission cannot send a request against the replacement selection
- **AND** a result from an obsolete selection cannot overwrite the new history

#### Scenario: Page becomes unavailable

- **WHEN** the answer has been saved but the bound page cannot confirm the edit
- **THEN** Buddy preserves the answer without claiming display or writing to an unrelated page
