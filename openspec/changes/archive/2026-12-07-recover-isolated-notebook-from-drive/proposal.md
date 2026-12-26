## Why

The replacement notebook restore can consume an archive already present on the tablet. Cloud reads still require the original tablet's local isolated checkpoint and mode, so a lost tablet makes its cloud backup unreachable.

## What Changes

- Discover and read a historical isolated backup through the replacement tablet's own admitted Google Drive grant.
- Hand the exact complete foreign notebook revision to the existing bounded package validation and explicit replacement restore.
- Preserve ordinary same-tablet backup, device identity, settings and provider qualification.

## Capabilities

### Modified Capabilities

- `notebook-restore-companion`: acquire the exact original notebook archive from the connected replacement tablet before entering the existing restore flow.

## Impact

Buddy's wired archive reader and Manager's connected transport gain a replacement recovery route. Existing backup markers, immutable archives, package validation and restore versions stay compatible.
