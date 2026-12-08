## ADDED Requirements

### Requirement: Opt-in RM1 maintenance qualification

The local test-key Buddy APK builder SHALL offer an explicit standalone RM1
maintenance profile using the existing `remarkable-buddies` package identity.
It SHALL produce one ARMv7 package requiring both `rm1` and
`remarkable-os=3.29.1.0-r0`, from a service-free source build containing its
selected public Google Desktop OAuth client ID. Generation and independent
observation SHALL bind the package, exact inventory, source build evidence,
profile, and dependency metadata with the existing pinned tools and temporary
test-key custody. The profile SHALL install its executable at
`/home/root/.local/lib/remarkable-buddies/reader-buddy` and keep all package
files under the same home directory. It SHALL contain no service units, native
components, packages for other architectures, or installation scripts. Ordinary
and RM2 resident profiles and historical strict receipts SHALL remain valid.
This profile grants no production signing, installer trust, or Reader support.

#### Scenario: The RM1 maintenance fixture is explicitly selected
- **WHEN** a qualifying registered ARMv7 executable is packaged using the local RM1 maintenance option
- **THEN** the authenticated package contains only the executable, its license and build metadata under the fixed writable home path
- **AND** its dependencies select RM1 firmware 3.29.1.0 and its completion remains not-qualified

#### Scenario: The package target or source input does not match
- **WHEN** the target lacks either exact dependency, the profile is combined with native inputs, the architecture differs, or the selected ID is absent from the executable
- **THEN** the corresponding admission, generation or verification step refuses and publishes no qualifying result

### Requirement: Manager admits the installed RM1 maintenance path

The connected Manager SHALL select the fixed RM1 maintenance executable for
backup operations only when the existing authenticated wired observation
identifies RM1, ARMv7 and unambiguous firmware 3.29.1.0 with no Buddy service,
and the local Vellum package records ownership of that regular, safely
permissioned executable under the exact RM1 maintenance dependencies. It SHALL
retain the established standalone behavior for other installations. A package
record SHALL NOT establish signing trust, version verification, or install
authority.

#### Scenario: Verified installation serves the normal backup commands
- **WHEN** the authenticated tablet and the installed-file and package checks agree
- **THEN** the normal wired backup commands dispatch to the package-owned executable with the existing inputs, checks and deadlines

#### Scenario: The RM1 package or executable does not match
- **WHEN** an apparent RM1 maintenance package has incompatible or ambiguous metadata, a mismatched target or an unsafe executable
- **THEN** Manager refuses to dispatch to that package without accepting a caller-supplied path or bypassing the existing connection checks
