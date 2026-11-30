# personalization-config-contract

## Purpose

Define the optional portable preference and bounded existing-writer configuration maintenance contract, separately from receiving-runtime activation and synchronization. See the [declaration and family contract](../../changes/archive/2026-11-06-preserve-personalization-documents/contract.md).

## Requirements

### Requirement: Optional portable personalization setting
The configuration SHALL contain defaulted version1 personalization enabled/text settings. It SHALL preserve valid multiline UTF-8 bytes up to16384, reject NUL/unsupported version, retain disabled text and make unset/empty text ineffective without deleting other settings/history/learning. Debug output SHALL redact the text.

#### Scenario: Default, disabled and exact text
- **WHEN** an old config is loaded or personalization is edited/disabled/cleared
- **THEN** old/default behavior is preserved, valid text roundtrips unchanged and only the selected preference changes.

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

### Requirement: Existing personalization report and custody compatibility
Personalization maintenance SHALL preserve its existing version1 input/report and public Report API, private text/readback and uncertainty semantics. The Store lease SHALL span the mutation and verified readback; report output SHALL remain historical data after that lease ends. Output failure SHALL NOT trigger another publication or imply rollback, running activation or output-held custody.

#### Scenario: Report output fails
- **WHEN** the original mutation has settled and report output accepts a prefix or fails immediately
- **THEN** no second publication or replacement report occurs and a successful disk readback remains distinct from current/runtime authority.

### Requirement: Explicit first saved configuration for an existing default installation

Buddy SHALL expose `check-existing-default` and `create-existing-default` on `--configuration-operation` with bounded version-1 reports and no stdin. An existing default installation SHALL require the ordinary Store lease and local-mode checks before creating the fixed canonical configuration. Existing Store data, credentials and recovery state SHALL be preserved. The clean and replacement flow SHALL retain its empty-root admission. Manager SHALL offer explicit review and confirmation for this action through the existing wired setup flow. Once a valid file exists, the existing saved-revision personalization editor SHALL apply.

#### Scenario: Check and create on an existing default installation

- **WHEN** the existing default Store is available and both known configuration files are absent
- **THEN** check returns missing without writes, and an explicit create may publish the built-in defaults at the canonical path using atomic no-clobber publication and verified readback.

#### Scenario: Earlier or incompatible config

- **WHEN** a valid canonical file already exists, the legacy config exists, or a config entry is unsafe, invalid or inaccessible
- **THEN** Buddy reports present for the valid canonical-only case and blocked otherwise, preserving all existing files.

#### Scenario: Concurrent or interrupted first save

- **WHEN** another writer creates a configuration first, or a possible publication cannot be verified
- **THEN** Buddy preserves the winner and never treats an uncertain response as a rollback. Manager can check the current disk state without replaying the original create.
