## MODIFIED Requirements

### Requirement: Shared browser and desktop foundation
The Manager SHALL render one Angular UI in browsers and Electron. It SHALL distinguish an unchecked tablet from an unavailable host connection, and state when installation, updates or configuration are unavailable.

#### Scenario: Open a host that can request a wired read
- **WHEN** a user opens the desktop Manager or a browser origin eligible to use the local helper
- **THEN** the Tablet screen identifies its host and shows that the tablet has not been checked. Opening the screen does not issue a tablet read or tell the user that setup is missing.

#### Scenario: Open a browser without a wired transport
- **WHEN** the browser origin cannot use the local helper, or the host reports missing setup after a read
- **THEN** Manager shows the unconfigured connection and its setup guidance. No device or package is reported as observed.

#### Scenario: Finish a read and disconnect
- **WHEN** the wired read succeeds
- **THEN** the screen shows the observed details and timestamp and removes the instruction to connect.
- **WHEN** the user then selects Disconnect
- **THEN** the screen clears the details and shows a normal disconnected state without a read-failure alert.
