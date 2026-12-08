# Require tablet ownership for Buddy provider connections

## Why

Manager currently offers its own Google Drive grant, which can appear connected while no tablet is available. A Buddy provider connection belongs to the tablet using it. Both Manager editions need the same behavior when that tablet is unavailable.

## What Changes

- Retire the detached Manager Google Drive account, including host credential custody, refresh, connection checks and revocation.
- Require provider operations and credential custody on the selected tablet. Manager may help the user complete browser consent through a bounded, connected flow.
- Keep existing local archive tools available and leave previous grants and external data intact.
- Keep cloud inspection and setup unavailable until supported tablet operations are available.
