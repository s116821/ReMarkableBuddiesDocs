## Why

A user with a compatible notebook archive already on a replacement tablet can use Buddy’s supported version-3 restore. Manager’s existing tablet-path preview only tries the version-2 same-actor operation.

## What changes

- Use the existing notebook preview, Confirm and Status controls for a data-only format-6 archive on an initialized, empty, compatible replacement tablet.
- Keep connected Drive recovery in the active [document-scoped backup change](../../document-scoped-buddy-sync/proposal.md). A replacement tablet still needs a read-only way to find and read another tablet’s backup with its own qualified Drive grant.

## Capabilities

### Modified capabilities

- `notebook-restore-companion` admits the existing version-3 replacement operation through the ordinary notebook restore panel.
