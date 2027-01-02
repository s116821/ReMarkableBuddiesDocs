## ADDED Requirements

### Requirement: Fresh conversation after deletion of a bound Buddy page

When the user deliberately asks a new question on the original source page after deleting its previously confirmed Buddy page, Buddy SHALL open a new adjacent page with a distinct conversation ID before invoking the model. Buddy SHALL retain the previous conversation in the store. Its exchanges SHALL remain eligible for ordinary contextual retrieval until the user deletes the stored conversation, without becoming turns in the new conversation.

#### Scenario: New question after the answer page was deleted
- **WHEN** Buddy has confirmed deletion of the old bound page and the user makes a fresh hold on the handwritten source
- **THEN** the replacement conversation starts with the new exchange and preserves the old conversation separately
- **AND** only the new request may produce a reply or page change there. Buddy never replays an operation or answer from the deleted page.
- **AND** future questions reuse the replacement while its binding remains current, including after the service restarts.

#### Scenario: The user also deletes the stored conversation
- **WHEN** the user removes the orphaned conversation from the store before making the fresh request
- **THEN** the fresh request can still start its own conversation. Buddy keeps the deleted conversation out of future contextual retrieval.

#### Scenario: The user leaves the notebook or an earlier write is unresolved
- **WHEN** the user leaves the page, a surviving page has moved, or Buddy cannot establish the outcome of the earlier creation
- **THEN** Buddy preserves the original request and its binding without inferring a deletion or redirecting the previous answer.
