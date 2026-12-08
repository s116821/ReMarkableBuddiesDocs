# Manager wired read-only observation

## Purpose

Describe bounded USB/SSH observation on configured Linux and Windows through the
shared Angular browser helper and Electron hosts. Device-specific verification,
package ownership, compatibility qualification and installation have separate
contracts.

## Requirements

### Requirement: Authenticated wired read-only observation
The Manager SHALL offer explicit bounded read-only tablet observations through a versioned host adapter only after verifying selected USB parent/interface identity, on-link route, interface-bound socket and an independently configured SSH host key before authentication. Protected authentication SHALL remain host-owned; no Buddy admin API or arbitrary renderer commands SHALL be exposed.

#### Scenario: Observe configured USB tablet
- **WHEN** the user explicitly requests observation through a supported configured host
- **THEN** bounded known-file and OS reads return sanitized actual model/firmware/architecture/service observations, and installation stays disabled

#### Scenario: Unconfigured or untrusted connection
- **WHEN** host setup/authentication is missing, USB/route proof fails or the peer key differs
- **THEN** the Manager reports the appropriate setup/disconnected/untrusted state without authenticating an untrusted peer, switching targets or changing the tablet

#### Scenario: Buddy has a local Vellum package record
- **WHEN** authenticated wired observation can read an unambiguous Buddy version from the supported local package database
- **THEN** the Installed Buddy row shows that version as a local package record even if the service unit is missing. Package provenance and executable identity remain independently evidenced.
- **AND** when the package declares an exact firmware dependency and observed firmware is consistent but different, the row shows the required and observed firmware.

#### Scenario: Buddy package metadata is unavailable
- **WHEN** the supported database or Buddy record is missing, unsupported, ambiguous or unreadable
- **THEN** ordinary wired observation still reports available model, firmware and service details, with unknown installed version and provenance.

### Requirement: Cancellation and identity invalidation
The Manager SHALL bound operations, invalidate old observations/results on cancellation, timeout, cable/route/interface or tablet boot change, and require explicit reconnection after failure rather than silently changing targets.

#### Scenario: Cable loss or stale result
- **WHEN** the selected connection changes, an operation times out or the user disconnects while a read is pending
- **THEN** the owned operation is cancelled and previous state cannot be presented as current or replaced by a late result

### Requirement: Shared UI with protected local host boundary
Browser and Electron SHALL use the same Angular observation UI and versioned adapter. The observation interface SHALL expose only narrow authorized observation/cancel calls. Separately specified owned-data inspection, provider authorization, personalization, binary identity and verified Manager download capabilities SHALL expose their own narrow authorized fixed actions without allowing arbitrary renderer commands or weakening observation, trust, origin/session or main-frame boundaries. Browser transport SHALL have an explicit user-launched loopback helper and host-controlled setup, with origin/session validation; ordinary webpages SHALL not directly open SSH or discover arbitrary local hosts.

#### Scenario: Browser helper ownership
- **WHEN** the user opens the helper-served local UI with protected host configuration
- **THEN** the same observation path is available without renderer access to authentication or arbitrary commands, while remote origins and unsupported hosts fail closed and show their setup boundary

### Requirement: Quiet automatic connection refresh
The shared Manager connection UI SHALL retain the last successfully verified status, details and original verification timestamp while an automatic observation is pending, without a new checking label, spinner or pending announcement. Initial and explicit user-requested reads SHALL retain visible pending feedback. Only a successful result SHALL advance the verification timestamp. Actual failed observation, connection/boot identity change, cancellation or disconnect SHALL still clear current details and prevent late-result restoration; existing explicit-reconnection and transport safeguards SHALL remain.

#### Scenario: Automatic observation pending and successful
- **WHEN** a previously observed connection starts a scheduled read
- **THEN** its last verified status, details and timestamp remain visible without a pending-state update, and a successful same-identity result replaces them with the newly verified sample.

#### Scenario: Explicit read
- **WHEN** the user starts an initial or manual connection read
- **THEN** the UI shows pending feedback until that request resolves.

#### Scenario: Failure or cancellation during automatic read
- **WHEN** a pending automatic read fails, observes a changed identity or is cancelled by disconnect
- **THEN** the UI clears current details according to the existing failure/cancellation contract and a late response cannot restore them or silently reconnect.

### Requirement: Report Windows USB device start failures

When an ordinary wired tablet read fails as disconnected before it establishes the initial USB connection, Manager SHALL report a Windows USB start failure if the configured, physically present USB device reports Device Manager Code 10 and the connection remained unchanged during the check. The Tablet view SHALL name the error and point the user to Device Manager. A failed read SHALL return no tablet observation.

#### Scenario: Configured USB device is present but failed to start

- **WHEN** the initial USB connection check reports disconnected, Windows reports Code 10 for the configured device, and the connection watcher saw no change during the check
- **THEN** browser and desktop Manager show that Windows could not start the tablet’s USB adapter and identify Code 10

#### Scenario: USB device absent or diagnosis unavailable

- **WHEN** the configured USB device is absent or Windows does not confirm the start failure
- **THEN** Manager retains the ordinary connection result
