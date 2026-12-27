## ADDED Requirements

### Requirement: First-generation original service handoff
A development-only rehearsal SHALL allow a separate process to verify the identity of both original RM1 services against a durable private record. The rehearsal SHALL only observe already-loaded units and SHALL confer no control or restoration authority.

#### Scenario: A second process recognizes the original pair
- **WHEN** the first invocation publishes its complete bounded record in a fresh protected stage and the supervisor retains the digest
- **THEN** a separate invocation SHALL verify the exact bytes, stage, boot, age, original process groups, service policy, pinned files and broker owner before reporting an unchanged pair.
- **AND** only the digest and fixed outcomes SHALL leave the private stage.

#### Scenario: Refuse incomplete or changed evidence
- **WHEN** publication would overwrite a file, or the record is missing, malformed, partial, stale, replaced, or mismatched with the supervisor, device or fresh observations
- **THEN** the operation SHALL refuse without modifying prior evidence, starting a unit, sending input or accessing a document.
