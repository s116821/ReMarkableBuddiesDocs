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

### Requirement: Show how to submit a typed question

When a Return trial is enabled, Buddy SHALL request a temporary “Type below · Return to send” hint on the idle subscription for the selected conversation. Buddy SHALL keep the shortcut off by default and SHALL NOT save the hint as part of the page or exchange.

#### Scenario: Waiting for a question

- **WHEN** the selected page has an idle Return subscription, an empty writable input, matching history and space beside the title
- **THEN** the editor can show the instruction until interaction or departure without taking focus
- **AND** the usual submission can proceed even when the hint cannot be drawn

#### Scenario: The shortcut is off or a reply is pending

- **WHEN** Return has its stock meaning or Buddy is waiting for a reply
- **THEN** Buddy does not request the idle hint
- **AND** the pending-answer subscription still offers its progress label
