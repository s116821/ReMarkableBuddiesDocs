# Manager Google Drive connection

## Purpose

Show an eligible connected tablet's Drive state in Manager and support a
tablet-owned consent flow when the tablet exposes it.

## Requirements

### Requirement: Drive status requires a supported tablet operation

Manager SHALL report Drive connection state only when the selected tablet supplies a supported status result. The shared Drive view SHALL offer reconnect guidance while disconnected and describe status as unavailable when the connected tablet cannot provide it. Releases SHALL expose no detached sign-in, grant refresh, check, disconnect, revocation or Drive inspection interface.

#### Scenario: Upgrade with a previous Manager grant

- **WHEN** a user opens Manager after using the former desktop grant
- **THEN** Manager SHALL leave those files and external account data undisturbed, SHALL offer no detached Google operation and SHALL derive no connection status from those files.

#### Scenario: Connected tablet without a Drive status operation

- **WHEN** the connected tablet lacks an eligible Drive status operation
- **THEN** Manager SHALL show that Drive status is unavailable and SHALL preserve the ordinary local archive actions.
