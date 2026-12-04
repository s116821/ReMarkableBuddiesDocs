## Why

The existing Manager can display a release with an additional Ubuntu installer, but its download host rejects the release before requesting any portable files. Users need a compatible downloader before the first release with a separate installer.

## What Changes

- Recognize one optional Ubuntu installer on the same official Manager release.
- Keep using the existing portable download, manifest and offline verifier in both host editions.

## Capabilities

### Modified Capabilities

- `manager-bundle-verification`: verify the portable bundle when the Ubuntu installer is offered separately.

## Impact

The change is confined to the shared Manager download host. The Ubuntu package and its publication are covered by the separate desktop packaging change.
