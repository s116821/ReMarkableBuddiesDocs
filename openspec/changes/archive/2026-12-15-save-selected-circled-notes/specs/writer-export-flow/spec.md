## ADDED Requirements

### Requirement: Shared stock circled saves retain the exact region

An explicit save of a circled part in a shared stock notebook SHALL use the already generated regional draft and its original page, selection geometry, and exact masked source. It SHALL use the selected note export path with the configured destination. Its normal destination association SHALL be separate from whole-page and whole-notebook associations. A draft-only request SHALL make no destination call.

#### Scenario: A deliberate circled save wins

- **WHEN** a circled save has a valid regional draft and the shared Worker acknowledges the exact admitted revision
- **THEN** the existing exporter may send the bound draft once and reports its verified or uncertain outcome.

#### Scenario: The same footprint is saved again

- **WHEN** the same original page and raster footprint match one prior normal regional association in the bound conversation
- **THEN** an update uses that association and retains the newly captured ink and draft. A deliberate separate save has its own correlation.

#### Scenario: The association or write cannot be established

- **WHEN** the regional association is ambiguous, the admitted selection loses, or the previous write remains unresolved
- **THEN** Buddy preserves the draft and follows the existing refusal or reconciliation behavior without sending another write.
