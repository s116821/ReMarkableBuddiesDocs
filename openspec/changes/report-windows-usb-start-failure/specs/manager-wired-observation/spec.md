## ADDED Requirements

### Requirement: Report Windows USB device start failures

When an ordinary wired tablet read fails as disconnected, Manager SHALL report a Windows USB start failure if the configured, physically present USB device reports Device Manager Code 10. The Tablet view SHALL name the error and point the user to Device Manager. A failed read SHALL return no tablet observation.

#### Scenario: Configured USB device is present but failed to start

- **WHEN** the wired read fails and Windows reports Code 10 for the configured USB device instance
- **THEN** browser and desktop Manager show that Windows could not start the tablet’s USB adapter and identify Code 10

#### Scenario: USB device absent or diagnosis unavailable

- **WHEN** the configured USB device is absent or Windows does not confirm the start failure
- **THEN** Manager retains the ordinary connection result
