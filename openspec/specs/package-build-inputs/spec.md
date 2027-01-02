# Strict hosted package build inputs

## Purpose

Expose the existing strict source-build phase as finite frozen inputs before APK generation. Actual remote qualification, signing/trust and device lifecycle remain separately selected work.

## Requirements

### Requirement: Strict build-only completion
The producer SHALL expose its existing strict tagged build phase independently
of APK generation. It SHALL require real source/SDK bindings and preserve existing
ordinary ownership/Git/raw-byte/compiler/runtime/pre-post checks. It SHALL publish
frozen binaries, canonical per-target metadata and retained evidence with a final
exclusive completion manifest only after both targets validate. No install or
signing authority SHALL follow.

#### Scenario: Both target builds complete
- **WHEN** original strict ARMv7 resident and AArch64 ordinary builds pass
- **THEN** exact output hashes and original source/SDK/profile identities are verified before the final completion marker

#### Scenario: Interrupted or changed input bundle
- **WHEN** a build fails, completion is absent, metadata contradicts expected identity or any output is missing, extra or changed
- **THEN** the operation refuses completion and preserves bounded diagnostics without signing or silently retrying

### Requirement: Explicit maintained workflow execution
Hosted build-input qualification SHALL use a default-off manual workflow over
normally owned full source/SDK checkouts, without source ownership or Git
configuration exceptions. Existing maintained toolchain/action/image primitives
SHALL be reused, and no automatic release or ordinary PR event SHALL dispatch it.

#### Scenario: Source delivery or ordinary PR check
- **WHEN** this implementation is pushed, reviewed or tested normally
- **THEN** no remote build-input qualification, APK/signing or device operation is dispatched

#### Scenario: Later explicitly selected build
- **WHEN** the manual gate is deliberately enabled with the exact reviewed source/tag plan
- **THEN** the workflow runs only the strict build-input phase with finite timeout, bounded diagnostics and documented ephemeral/retained outputs

### Requirement: Executable pinned tool admission and bounded private diagnostics
Both package entry points SHALL share regular/name/content-pin admission and
ordinary POSIX read/execute readiness checks before build/container/signing. The
task owner's effective access and pinned cap-dropped image identity's applicable
permission class SHALL permit tool use; equivalent non-special modes SHALL NOT
be needlessly excluded. Production admission SHALL NOT change permissions.
Existing rechecks SHALL refuse later loss of readiness before completion.

Private phase diagnostics SHALL reuse the existing finally-based stream writer,
accepting only the existing8192/16384 combined profiles or the exact existing
generation65536-stdout/None-combined profile. All output/stderr/time/process bounds
SHALL remain unchanged. Fresh private work paths SHALL retain outer phase errors
without new key access, environment dump, container mount or public artifacts.
They SHALL NOT claim recovery of discarded nested-tool stderr.

#### Scenario: Correct bytes without executable readiness
- **WHEN** the pinned POSIX tool has0664 or owner-only0744 permissions for the selected owner/image identities
- **THEN** admission refuses before build/image execution or signing, without chmod or retry

#### Scenario: Equivalent readable executable modes
- **WHEN** actual tool bytes and effective permissions satisfy both task-owner and image read/execute needs with ordinary non-special modes
- **THEN** ordinary admission proceeds without an exact0755 whitelist or loss of other source checks

#### Scenario: Phase failure with private diagnostics
- **WHEN** a bounded generation or observation command fails or reaches its unchanged deadline/output cap
- **THEN** captured bounded outer stdout/stderr remain private while owned cleanup and refusal semantics remain unchanged

### Requirement: Explicit strict receipt consumption
The packaging-only consumer SHALL accept an independently supplied completion
digest and original producer identity, call the strict input verifier without
weakening its canonical inventory/hash/profile/source/SDK checks, and stage the
original binary and build metadata bytes without rebuilding. It SHALL recheck the
actual full release source/license and every field of the historical and newly
observed independent SDK proofs under the correspondence requirement below.
Tuple/list JSON normalization SHALL NOT discard identity fields.
Original build producer and packaging executor revisions SHALL remain distinct.

#### Scenario: Accepted frozen input bundle
- **WHEN** externally pinned completion, all actual input bytes and original producer/source/SDK identities agree
- **THEN** packaging stages checked original bytes without calling a compiler or target runtime

#### Scenario: Changed or substituted input
- **WHEN** completion, inventory, bytes, source/license, producer, an unclassifiable SDK proof identity, tool or required resident bundle differs
- **THEN** admission refuses before generation, without rebuilding, rewriting metadata or substituting inputs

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

### Requirement: Explicit historical SDK proof correspondence
The consumer SHALL compare all fields, types and structure of both retained
target proofs and a newly observed independent SDK proof. The existing
`sdk_release_source` observer SHALL remain unchanged and SHALL require complete
stability within every observation. Historical/current equality MAY be recorded
as `historical-proof-equal`. Exactly one Git-directory ctime leaf difference at
`$.location_identity[1][3]` between well-formed location records MAY be classified
as `historical-git-ctime-only-revalidated`, with actual old/current nonnegative
integer values retained. Every other difference SHALL refuse before generation.
Neither classification SHALL claim continuous historical custody.

The consumer SHALL preserve both complete normalized proofs, classification and
explicit difference in private operation evidence, and bind that record's
bytes/digest, classification and difference into completion provenance. Original
build receipts/private evidence and signed metadata SHALL remain unchanged.
No allow-drift flag, field-dropping projection, replacement proof or compiler
rerun SHALL establish correspondence. After admission, each fresh full proof
SHALL equal the initially admitted current proof, including ctime; later changes
SHALL refuse rather than being reclassified.

#### Scenario: Historical Git-directory ctime alone differs
- **WHEN** both complete retained proofs agree and fresh independent observation differs only at the Git-directory ctime leaf with valid actual values
- **THEN** packaging may proceed as freshly revalidated content correspondence, preserving full proofs and explicit difference without claiming unchanged historical custody

#### Scenario: Historical proof is identical
- **WHEN** complete historical/current proofs agree after tuple/list normalization
- **THEN** equality is recorded without implying continuous observation or weakening later full-proof stability

#### Scenario: Any other historical identity differs
- **WHEN** root identity/ctime, Git device/inode/mode, source/raw-file/tag/manifest/remote/conversion field, type, key inventory or proof structure differs, alone or alongside ctime
- **THEN** correspondence refuses before generation without rewriting evidence or substituting a source

#### Scenario: Current proof changes after admission
- **WHEN** even Git-directory ctime alone changes during later packaging rechecks
- **THEN** the operation refuses at the next boundary and publishes no completion, preserving the first failure without reclassification or retry

### Requirement: Fixed isolated mount access
Both packaging entrypoints SHALL bind the admitted tool file readonly at /tool/apk
and SHALL retain the private tool parent and container UID/GID0 with no added
capabilities. Only newly created artifact staging may be initialized writable by
that identity inside a private owned work root; frozen inputs SHALL NOT change.

#### Scenario: Accessible private staging
- **WHEN** fresh work is owned/private0700, its artifact child permits container
  read/write/traverse, and all mounted staged directories/files permit required
  applicable UID0/GID0 read/traverse
- **THEN** the existing bounded phase may start with exact readonly tool-file bind

#### Scenario: Bad work or staged access
- **WHEN** work is symlink/nonordinary/nonprivate/nonowned, a staged entry is
  symlink/nonordinary/inaccessible, or required permissions drift
- **THEN** admission or the next recheck refuses without completion or chmod

#### Scenario: Observation and final boundaries
- **WHEN** generation returns and actual control/artifact files exist
- **THEN** required readonly observer access is admitted before its phase and
  rechecked after observation and before final-copy/completion boundaries, with
  signing, separate SPKI control, root/root inventory and cleanup limits retained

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
