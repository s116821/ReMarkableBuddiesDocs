## MODIFIED Requirements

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
