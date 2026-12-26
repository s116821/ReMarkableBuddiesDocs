## ADDED Requirements

### Requirement: Submit queued while a shared Reader answer is being saved

When the active shared Reader has just stored a generated answer and has yet to claim its page output, Buddy SHALL check the existing question listener for a queued Submit. It SHALL accept that text once as a new message only for the same live question, editor visit, binding and exact answer publication. The prior answer SHALL remain available as unconfirmed context. No part of this transition authorizes editing a previous turn or enrolling handwriting examples.

#### Scenario: A follow-up refers to the answer that just arrived

- **WHEN** Reader has retained “8” and an explicit “double that” is waiting on the same question before output begins
- **THEN** Buddy retains the follow-up once, includes “8” in its context and keeps the original source
- **AND** the earlier answer does not write over the new submission or gain a display confirmation.

#### Scenario: An old offer arrives after the document has changed

- **WHEN** the visit, page, selection or answer differs, or output has already been claimed
- **THEN** the old question cannot clear the draft or send a follow-up.
