## ADDED Requirements

### Requirement: A new shared Reader page shows the interpreted question before answer generation

On the newly created first shared Reader page, Buddy SHALL stage the existing conversation heading and exact acknowledged interpreted question before sending the provider request that generates its answer, while the current installed page, binding and input admission allow that write. The staged question SHALL be visible during that wait. A separate pending indicator is optional and SHALL NOT delay the request. The interpreted question and its source SHALL remain in the same exchange.

Buddy SHALL use the current guarded renderer for each write. Answer generation SHALL NOT wait for the staged text to be saved. Before typing the answer, Buddy SHALL verify that it can safely append to the same exchange on the same page, preserve any user edits, and avoid typing the heading or question a second time. If the user moves away after interpretation is acknowledged, Buddy SHALL preserve the saved question and its source in the original conversation and make no further page write for that request. If the staged write cannot be verified, Buddy SHALL leave any result associated with its original conversation and preserve the existing cancellation and uncertainty rules. Staging the question SHALL NOT imply that the answer was sent or saved.

#### Scenario: The first shared question is visible while the provider works

- **WHEN** a newly opened shared Reader page remains writable and the Reader acknowledges the exact interpreted handwritten question
- **THEN** Buddy shows the question on that page before the answer request, and the subsequent answer appears below it once when safe append is verified
- **AND** Buddy preserves the source page and uses the same conversation and exchange

#### Scenario: The staged question loses its write authority

- **WHEN** the page changes, the user edits the staged content, or a write may have occurred without a verifiable result
- **THEN** Buddy preserves the current page and edits, keeps the acknowledged question and source with any retained result in its original exchange, and does not repeat an uncertain write or claim answer completion
