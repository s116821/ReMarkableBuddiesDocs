## ADDED Requirements

### Requirement: Use Writer in the shared editor with Reader disabled

Buddy SHALL allow a qualified installed editor to start and accept typed Writer requests in an existing bound shared conversation when current effective settings enable Writer and disable Reader. It SHALL check the shared document, settings, editor and service ownership before use. It SHALL refuse stale submissions and deny both modules when both are disabled.

#### Scenario: Draft and revise with only Writer enabled

- **WHEN** a user submits a note request and later a revision in an existing bound shared editor with only Writer enabled
- **THEN** Buddy SHALL retain each message once, draft and revise in that conversation and preserve the selected source
- **AND** neither request SHALL authorize a save to an external destination

#### Scenario: Reading stays disabled

- **WHEN** a user submits a reading question in that editor
- **THEN** Buddy SHALL keep the request and explain that Reader is off without generating or publishing a Reader answer or starting research
- **AND** Writer enablement alone SHALL NOT authorize a Reader release, new Reader capture or Reader-only startup
