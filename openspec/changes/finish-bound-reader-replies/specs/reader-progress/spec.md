## ADDED Requirements

### Requirement: Feedback while reading a new handwritten question on a reused page

When a handwritten request opens a previously written conversation to the right in a local notebook, Buddy SHALL offer temporary Working… feedback using the current editor connection after starting recognition. Presentation SHALL add no document edit, model call, connection or wait for acknowledgement.

#### Scenario: A previous answer is visible

- **WHEN** recognition starts with the bound conversation selected and space beside its heading
- **THEN** the editor offers the temporary label while preserving the previous exchange and any draft
- **AND** the label retires when recognition ends, the user leaves or the field changes

#### Scenario: Feedback is unavailable

- **WHEN** the editor cannot show the label or its connection closes
- **THEN** Buddy continues processing the captured question without retrying the label
- **AND** writing the question, an answer or a clarification still requires a fresh check of the original destination
