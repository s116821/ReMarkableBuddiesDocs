## MODIFIED Requirements

### Requirement: Explicit successor observer preserves released reports
The component SHALL expose the existing bounded v3 inspection route before runtime startup for formats 1 through 4 and ordinary format 6 notebooks with a verified source-target origin. It SHALL preserve the original selector and report 1 and 2 restrictions. Inspection SHALL NOT create, adopt or repair storage.

#### Scenario: Old and new request paths
- **WHEN** a legacy inspection or explicit v3 inspection is requested
- **THEN** only its defined version is emitted and no Reader, provider or device activity starts
- **AND** legacy reports continue to refuse newer notebook formats

#### Scenario: Inspect an ordinary notebook after source capture
- **WHEN** a current or retained format 6 notebook has matching completed preparation, owner, generation, inherited features and contract evidence
- **THEN** the observer reports format 6 and counts each owned path once using the existing access and work limits
- **AND** the current capabilities must match the current generation and source-target records stay in their existing domain totals

#### Scenario: Unknown or unsupported origin
- **WHEN** a generation is shared, has an unverified restore history or lacks consistent evidence of a completed ordinary preparation
- **THEN** no complete total is published and the observer leaves the store unchanged
