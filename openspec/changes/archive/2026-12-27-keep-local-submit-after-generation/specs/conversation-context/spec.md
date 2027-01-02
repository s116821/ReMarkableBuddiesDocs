## ADDED Requirements

### Requirement: Submit queued while a Local Reader answer is being saved

When the installed Local Reader saves a generated answer to a typed question, Buddy SHALL check the existing question listener for a queued Submit before claiming the answer's page write. Buddy SHALL accept the new text once, only against the same saved question, live editor visit, current binding and root of that exact answer publication. The generated answer SHALL remain in conversation context with delivery unconfirmed. Buddy SHALL use the existing listener without adding another subscription or wait.

#### Scenario: A second typed message arrives during answer publication

- **WHEN** Local Reader has stored a generated answer and an explicit Submit is queued on that question before page output starts
- **THEN** Buddy SHALL retain the new message once and send it only after confirming the exact draft clear
- **AND** the next request SHALL retain the original bound source and include the earlier answer as unconfirmed context
- **AND** Buddy SHALL suppress the earlier answer's page write.

#### Scenario: A queued Submit is stale

- **WHEN** the live visit, binding, saved question or answer root differs, or page output has already begun
- **THEN** the old listener SHALL NOT authorize clearing the draft, sending a follow-up or writing to a different page.
