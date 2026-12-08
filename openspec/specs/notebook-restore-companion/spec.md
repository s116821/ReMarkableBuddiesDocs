# Notebook restore companion

## Purpose

Provide explicit same-actor and replacement notebook archive preview, confirmation and status through the existing browser and Electron restore lifecycle.
## Requirements
### Requirement: Explicit notebook restore family

Manager SHALL offer version-2 same-actor notebook restore and version-3 replacement notebook restore through the existing tablet-path notebook panel. Family and exact source SHALL remain fixed after Ready through original intent custody, Apply, Status and cancellation. Positive notebook previews, intents and observations SHALL require complete media. Existing legacy restore SHALL retain its original version-1 admission.

#### Scenario: Prepare and confirm the same tablet’s notebook archive

- WHEN a user previews a notebook archive already on the wired tablet and `prepare-notebook` returns Ready
- THEN Manager keeps the original version-2 intent in private custody and requires a separate confirmation for `apply-notebook`.

#### Scenario: Prepare a data-only notebook archive on a replacement tablet

- WHEN the existing notebook preview receives a strictly validated `unsupported` report from `prepare-notebook` on the same authenticated connection and boot
- THEN Manager may invoke `prepare-replacement` once for that exact archive and invocation within the original deadline.
- AND Buddy admits only a foreign-actor data-only format-6 archive with complete media and an initialized, empty destination in Local-only or unset mode. Manager shows the replacement preview and retains the original version-3 intent. Only separate Confirm can invoke `apply-replacement`, and only the original `status-replacement` can reconcile it.

#### Scenario: Invalid report or unavailable command

- WHEN the original notebook command is absent, its report is lost or malformed, it returns Busy or another refusal, the reference no longer matches, or authority changes
- THEN Manager stops that preview without a replacement Prepare or legacy fallback. It does not retry a possibly dispatched Apply.

#### Scenario: Consistent but incomplete notebook media claim

- WHEN a notebook response or original intent declares incomplete media even if all other fields agree
- THEN Manager refuses that notebook-positive frame while preserving valid incomplete-media legacy admission.

### Requirement: Reused bounded restore lifecycle
The notebook capability SHALL reuse existing maintenance ownership and finite
restore lifecycle semantics. Both application surfaces SHALL preserve private
inputs, captured cancellation, observation quiescence, expiry and original uncertain
outcomes without granting runtime, native, settings or retry authority.

#### Scenario: Uncertain apply followed by a desired-state observation
- **WHEN** apply-notebook has an unknown original result and an explicit status-notebook later observes the desired data
- **THEN** Manager reports that later observation without changing the earlier outcome or replaying Apply

#### Scenario: Concurrent maintenance, stopped wait or disconnected tablet
- **WHEN** another maintenance owner is active, the captured wait is canceled, or current tablet identity is lost
- **THEN** the common ownership/cancellation boundaries prevent stale or cross-family dispatch and preserve any already-possible mutation as uncertain

#### Scenario: Browser and Electron use the new capability
- **WHEN** either shared Angular surface performs notebook preview, confirmation, cancellation or retained-status inspection
- **THEN** the actual narrow host bridge applies the same family and lifecycle checks and excludes original paths/full intents from the safe view

### Requirement: Recover an original Drive notebook backup on a replacement tablet

Buddy SHALL allow a connected replacement tablet in Local-only or unset mode to discover and read isolated backups using its own eligible Google Drive grant. Buddy SHALL verify the installed app, app-data scope, current account and exact protected grant. The source tablet's local checkpoint, grant, actor and mode SHALL remain unnecessary to this read. Recovery SHALL preserve the replacement's actor, mode and provider grant. It SHALL leave cloud contents and the installed Store unchanged until the existing explicit restore flow is confirmed. Transfer uses the existing private staging.

#### Scenario: Discover a backup after loss of the source tablet

- WHEN an admitted replacement tablet reads the verified app's private Drive space with its own current grant
- THEN Buddy supplies bounded historical backup sources under that app and account, with opaque source references and the original recorded device and backup labels.
- AND it refuses unavailable or incomplete provider evidence and ambiguous roots. It never identifies the old account or author from an opaque original grant digest or invents an old mode epoch.

#### Scenario: Select and download a complete foreign notebook revision

- WHEN the user explicitly selects an original source and revision
- THEN Buddy verifies the private root and exact marker chain, binds the original marker and manifest digests, and obtains the actor and generation from the hash-verified data-only format-6 manifest.
- AND Buddy refuses a missing or changed source, ambiguous history, absent notebook provenance, a same-actor source, or declared incomplete media. The root device label describes the provider record and does not attest a physical device-to-actor association.
- AND Buddy streams the exact bounded closure with the original selection and provenance. Manager requires a successful complete transfer and the existing Buddy package oracle before invoking the existing replacement restore flow. Only the original explicit version-3 intent may Apply or reconcile the result.

#### Scenario: Recovery loses authority during observation or transfer

- WHEN the authenticated tablet or mode changes, the protected current grant disappears or does not verify, the original selection changes, or the transfer ends without a complete successful receipt
- THEN Manager exposes no verified archive, keeps existing private staging and uncertainty rules, and makes no automatic restore or retry. Recovery never renews or replaces the tablet's grant.
