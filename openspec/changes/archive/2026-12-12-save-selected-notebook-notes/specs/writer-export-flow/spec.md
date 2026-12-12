## ADDED Requirements

### Requirement: Shared stock note saves use the winning document revision

A deliberate stock current-page save in shared mode SHALL retain the exact bound draft, source, destination, correlation and original operation in the selected document. The existing shared Worker SHALL acknowledge the exact admitted save revision before that live request may send to the configured destination. The exporter SHALL recheck the selection at handoff and retain its verified or uncertain outcome through existing conditional publication and recovery.

#### Scenario: A deliberate current-page save wins

- **WHEN** a selected stock request explicitly asks to save and the Worker confirms its exact admitted revision
- **THEN** Buddy may write once using the configured destination and original correlation
- **AND** it reports a save only after verification. A draft-only request makes no destination call.

#### Scenario: A competing revision interrupts a save

- **WHEN** a competing selection supersedes the admitted save before dispatch, or the original request lacks an exact Worker acknowledgment
- **THEN** Buddy sends nothing for that stale request and preserves the selected winner.
- **AND** once Buddy records that the original attempt was unsent, a fresh explicit save can proceed under a new winning admission.

#### Scenario: A write is uncertain or the conversation reopens

- **WHEN** destination acknowledgement is uncertain after dispatch or the conversation reopens
- **THEN** Buddy retains the original attempt and its honest status, with no replay or new authority from stored history.
