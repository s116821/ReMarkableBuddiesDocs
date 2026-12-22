## ADDED Requirements

### Requirement: Match the RM2 editor to the released SDK

The strict input producer and receipt verifier SHALL bind both target builds
to the same independently verified SDK release tag and exact commit. The
producer SHALL NOT require a native archive. Both packaging paths and the
public-key observer SHALL use the corresponding pinned archive, firmware
dependency and recovery profile for ARMv7. The Qt editor's profile and plugin
hashes SHALL match those compiled into the selected Buddy release.

The hosted workflow SHALL default to v0.2.0. Choosing an SDK alone SHALL NOT
dispatch a build, sign a package or grant installation authority. AArch64 SHALL
record the selected SDK while retaining the ordinary file layout without RM2
native files. The separate RM1 maintenance profile remains unchanged.

#### Scenario: Build an RM2 Qt editor package
- **WHEN** the source consumes the approved Qt SDK release and the supplied archive matches its pinned profile and plugin
- **THEN** the ARMv7 package targets RM2 firmware 3.29.2.1 and carries the Qt plugin, recovery data and stock recovery units
- **AND** the verified package metadata identifies the same SDK and archive and remains unqualified

#### Scenario: Refuse a mixed package
- **WHEN** a tag, resolved commit, target, native bundle or embedded plugin disagrees with the selected release
- **THEN** the builder refuses completion without substituting another firmware profile

#### Scenario: Verify an earlier receipt
- **WHEN** both targets retain the approved v0.2.0 proof
- **THEN** the original 3.28.0.172 payload and package metadata still apply

## MODIFIED Requirements

### Requirement: Shared bounded test-key packaging
The consumer SHALL reuse the original builder's generation and separate
public-key-only observation stages with unchanged tool and image pins,
isolation, timeouts, owned cleanup and generation-control SPKI channel.
Both entry points SHALL require the exact native archive digest selected by
the verified SDK and preserve the original v0.2.0 bundle digest. Source,
receipt/proof and staged inputs SHALL be rechecked across operation boundaries.
Only a successful complete observation SHALL publish an exclusive final receipt
bound to accepted build inputs and packaging executor, with not-qualified status.
The original build-based CLI SHALL preserve its earlier firmware selection
for existing callers.

#### Scenario: Both packaging phases succeed
- **WHEN** generation completes, its ephemeral private key is disposed and owned container absence confirmed, then separate public-key-only observation succeeds
- **THEN** only checked actual artifacts and the final not-qualified completion are retained without exporting a private key or granting installation authority

#### Scenario: Refusal, failure or changed inputs
- **WHEN** generation or observation fails or any admitted input/proof changes before completion
- **THEN** no completion receipt is published, useful diagnostics remain and no retry or trust bypass occurs
