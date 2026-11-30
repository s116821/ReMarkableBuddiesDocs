## MODIFIED Requirements

### Requirement: Guarded existing-writer maintenance

The fixed inspect/set/disable/clear commands SHALL select one explicit configuration, bound and validate mutation input, compare the whole-file revision, atomically replace only the personalization member and verify the exact setting and digest on disk. The owner of the ordinary Store SHALL retain exclusive custody across the mutation and its readback. A compatible running service SHALL permit the same guarded edit through that owner. An unrelated or unverified owner SHALL keep the original Busy or refusal result. The operation SHALL preserve unrelated raw values, sparse and null declarations, and the existing legacy format1 and ready ordinary notebook4 admissions. Legacy2/3 and unsupported, missing, incomplete or selected notebook state SHALL retain their previous refusals.

#### Scenario: Mutation and verified readback

- **WHEN** the command receives the current revision and a valid set, disable or clear for a supported ordinary Store
- **THEN** the owner changes only the selected preference and reports success only after the exact setting and file digest have been read back without logging any prompt text

#### Scenario: Live save and stale revision

- **WHEN** two commands present the same disk revision to a running service that owns the configuration
- **THEN** at most one change commits and a stale request cannot replace it, including if an answer is in progress

#### Scenario: Version-compatible reply

- **WHEN** a compatible caller explicitly requests next-request semantics and the ordinary owner verifies the save
- **THEN** the response may report `next-request`, whereas callers using the original invocation retain its existing success, Busy and failure contract

#### Scenario: Refusal outside ordinary ownership

- **WHEN** the owner, target configuration, format, notebook readiness, permissions or input cannot be verified
- **THEN** the operation refuses without starting a second writer, repairing storage or publishing configuration

#### Scenario: First configuration or a different owner

- **WHEN** a default installation has no saved configuration yet, or legacy Drive sync or a selected notebook or memory configuration owns the service
- **THEN** the existing setup or maintenance rules apply and the command does not report a live preference change

#### Scenario: Unrelated saved declarations remain unchanged

- **WHEN** unrelated fields are omitted, sparse or explicitly null and the owner saves the personalization setting
- **THEN** those declarations retain their existing values and representation

### Requirement: Honest reload and request snapshot boundary

Buddy SHALL capture the effective personalization once for each accepted ordinary Reader or Writer request, including a preset or continued conversation. Request acceptance SHALL use the latest preference the running owner has published, or the startup preference before its first publication. Request acceptance SHALL capture the preference without waiting for a concurrent save. The request SHALL retain that preference through completion. After the running owner verifies and publishes a change, the next request it accepts SHALL use that preference. A published disable, clear or valid empty value SHALL remove its effect. A disk-only acknowledgement SHALL confirm only the saved file. Reloading the preference SHALL leave the rest of the running configuration intact.

#### Scenario: Change during one answer

- **WHEN** the running owner verifies and publishes a Manager edit after one request starts and before the next is accepted
- **THEN** the first finishes with its original preference and the next uses the verified new value without a restart or additional provider call to reload it

#### Scenario: Configuration cannot be validated

- **WHEN** the preferred value cannot be read as a complete valid update
- **THEN** the ordinary request can use the last verified preference and no private text is exposed in diagnostics

#### Scenario: Exact configuration revision during a request

- **WHEN** the running owner verifies a personalization-only edit while an operation still uses the saved configuration
- **THEN** its configuration revision check accepts the verified new bytes and rejects an out-of-band rewrite with different bytes, even when its JSON is equivalent

#### Scenario: Selected configuration stays isolated

- **WHEN** an operation receives a preference from an admitted selection or prepared source
- **THEN** a different ordinary configuration cannot override its selected value or change the established admission decision
