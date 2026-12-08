## ADDED Requirements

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
