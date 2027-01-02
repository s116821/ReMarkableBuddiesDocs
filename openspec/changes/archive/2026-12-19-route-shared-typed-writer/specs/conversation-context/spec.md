## ADDED Requirements

### Requirement: Draft and refine notes from shared typed conversation turns

In the installed shared editor Buddy SHALL use the existing bound conversation for typed Reader questions and requests to draft or refine a note. Each submission SHALL appear once as written. The selected draft SHALL retain the source and conversation needed for a later explicit Save.

#### Scenario: Turn an answer into a note

- **WHEN** the user submits a request to turn an explanation into a note after a Reader answer and Writer is enabled
- **THEN** Writer SHALL use the original typed message, relevant conversation history and bound source without starting a new conversation or asking the user to resubmit
- **AND** Buddy SHALL display the draft under the new request above earlier exchanges without exporting it

#### Scenario: Refine the visible draft and continue

- **WHEN** the user requests a revision to an identified current draft
- **THEN** Buddy SHALL revise that draft in the same conversation and preserve the earlier exchange
- **AND** Buddy SHALL allow a Reader question about the revision or a separate deliberate Save of that revision

#### Scenario: No valid draft action

- **WHEN** the relevant module is disabled or a requested refinement has no identifiable current draft
- **THEN** Buddy SHALL explain the limitation or request clarification without creating or exporting a note
- **AND** a superseded request SHALL NOT write a late response over the newer exchange
