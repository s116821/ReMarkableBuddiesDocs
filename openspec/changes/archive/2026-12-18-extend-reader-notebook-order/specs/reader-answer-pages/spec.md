## ADDED Requirements

### Requirement: Reader questions in longer notebooks

The installed RM2 Qt preview SHALL support up to 256 original notebook pages plus one new conversation page. It SHALL preserve the complete ordered history at capture and after reopening. Increasing the page count SHALL NOT expand the content supplied to the model.

#### Scenario: A question in the middle

- **WHEN** a supported longer notebook has an ordinary page to the right of the question
- **THEN** insert the conversation between them under the same identity and order checks as a shorter notebook and retain all existing pages

#### Scenario: Reopen at the supported limit

- **WHEN** a 257-page notebook already contains a verified adjacent conversation
- **THEN** Reader can use that binding without a second insertion and the stored capture remains readable

#### Scenario: A fresh insertion would exceed capacity

- **WHEN** the notebook has 257 pages and no usable adjacent conversation
- **THEN** refuse before insertion without writing to an ordinary page or sending a substitute request
