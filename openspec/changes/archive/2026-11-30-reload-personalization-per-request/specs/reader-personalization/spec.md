## REMOVED Requirements

### Requirement: Immutable startup preference and default preservation

**Reason**: The process-wide copy prevents an edit from affecting the next question.

**Migration**: A request keeps its own accepted preference. Older saved settings remain valid.

## ADDED Requirements

### Requirement: Reader keeps one preference per question

The ordinary Reader SHALL capture one verified preference at question acceptance and supply it only when assembling the answer context. Handwriting recognition and source retrieval SHALL remain independent of the preference. The receiver SHALL preserve the exact verified question, routing and memory admission. An empty, disabled or absent preference SHALL preserve the existing provider sequence.

#### Scenario: Edit between recognition and answer

- **WHEN** the running Buddy verifies and publishes a Manager edit after a question starts and before Reader finishes verification or answer generation
- **THEN** that answer uses the preference from acceptance and the following accepted question uses the new one

#### Scenario: Clear after an answer

- **WHEN** the running Buddy verifies and publishes a disable or clear before it accepts the next question
- **THEN** the next answer has no personalization text, its visible conversation and source are unchanged and the ordinary default provider sequence is preserved
