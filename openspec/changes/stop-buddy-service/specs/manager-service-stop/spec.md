## ADDED Requirements

### Requirement: Match the resident editor and vendor pair to the RM2 firmware
The host SHALL select the reviewed 3.28.0.172 or 3.29.2.1 layout from a
consistent firmware and kernel observation. It SHALL bind the editor, companion,
group mounts and protected records to that layout and retain the separate
requirement for a qualified production binding.

#### Scenario: Qt editor on firmware 3.29.2.1
- **WHEN** the observed platform uses the Qt editor
- **THEN** Manager checks the Qt plugin and its profile, the matching vendor executables and both groups under the unified root mount
- **AND** no candidate match alone permits Stop

#### Scenario: Mixed firmware observations
- **WHEN** any required artifact, profile or group belongs to a different layout
- **THEN** the observation is refused without switching to the other version or submitting a command

### Requirement: Windows inventory optimization preserves fresh identity custody
Windows snapshot inventory SHALL query the same local MSFT_NetAdapter provider and nine identity/state fields through a fresh fixed query in a bounded isolated subprocess. It SHALL require exactly one selected GUID, preserve boolean/null values and lossless UInt64 identity, and retain the existing three-second subprocess timeout, output bound, notification checks, native ancestry/routes and all Stop deadlines. It SHALL NOT cache observations, fall back to another provider, elevate privileges or qualify Stop from local timing alone.

#### Scenario: Local inventory query stalls or changes identity
- **WHEN** the inventory child times out, fails, returns malformed/ambiguous results or the independently sampled identity changes
- **THEN** the existing wired boundary refuses, the child timeout terminates and waits for its process, and no stale observation or alternate query authorizes contact.

### Requirement: Explicit fixed-service stop with qualified lifecycle admission
Both companions SHALL require a separately reviewed, explicitly confirmed stop of only the fixed Buddy service on the original verified wired connection and boot. The host SHALL revalidate the original invocation, supported loaded unit/package/runtime identity and source-backed supported-profile predicate and independently accepted shutdown qualification before submission. Unknown or changed native ownership or unsupported stop policy SHALL refuse without mutation. No arbitrary command/unit/PID, start/restart, force-kill fallback, recovery, provider or native page operation SHALL follow.

#### Scenario: Supported original service is deliberately stopped
- **WHEN** the original unexpired review still matches a qualified current service lifecycle and the user confirms
- **THEN** the host submits only one fixed stop request and independently reads bounded current OS state without claiming native restoration or flush durability.

#### Scenario: Native owner or loaded unit cannot be qualified
- **WHEN** the service's invocation, package/unit policy or ordinary/resident source-backed evidence or shutdown qualification is absent, changed or unqualified
- **THEN** Stop is unavailable before dispatch; no signal, stop job, unit repair or alternate recovery is attempted.

#### Scenario: Navigate away from Stop controls
- **WHEN** the operator changes tasks after opening the Tablet Stop controls
- **THEN** pending work and retained original outcomes remain reachable through Activity without replay, while an unused Ready review, including a late hidden review, is invalidated without granting new stop authority.

### Requirement: Delivered resident package records remain closed and source bound
Resident Stop admission SHALL use only the independently qualified PACKAGE/Profile6/Lease3 contract defined in package-record-contract.md. The host SHALL bind fixed package paths, all twelve protected artifacts, the original nested rm-sync ServiceBaseline1, current companion identity/group observations, both fixed vendor policy projections and every private fact in the original sample digest. Historical LEGACY schemas, missing or contradictory companion records, observed-policy enrollment and unqualified build tuples SHALL refuse. Both production qualification registries SHALL remain empty during this proposed source reconciliation. The public protocol and unit-scoped Stop intent SHALL remain unchanged.

#### Scenario: Complete package shape has no production qualification
- **WHEN** a synthetic or observed package has matching Profile6/Lease3 and companion facts but its exact build/unit/policy/platform tuple has not passed the independent enablement gate
- **THEN** Stop remains unavailable with zero submissions; matching versions, hashes or a successful development experiment cannot enroll it.

#### Scenario: A proposed tuple weakens the companion watchdog invariant
- **WHEN** the original baseline or current rm-sync WatchdogUSec differs from zero, including when a proposed tuple agrees with that nonzero value
- **THEN** resident Stop admission refuses independently of tuple matching, preserving the fixed vendor-source invariant.

#### Scenario: Companion or package evidence differs from the original review
- **WHEN** an original companion record, fixed artifact, loaded policy, incarnation, group/context, package path or canonical private sample differs or cannot be observed within bounds
- **THEN** review or confirmation refuses before dispatch without dropping fields, translating legacy records, repairing an installation or granting native recovery authority.

### Requirement: Historical stop outcome remains separate from current service state
Possible submission without an admitted complete result SHALL remain unknown. Later inactive state SHALL NOT settle historical uncertainty, establish native restoration or automatically continue maintenance. Stop waiting SHALL cancel only its original local transport wait and SHALL NOT cancel or reverse a remote systemd job. Eight possible-submission and thirty-two-invocation/fence limits SHALL refuse without eviction; a connection's unknown history SHALL block another stop within host lifetime even after reboot.

#### Scenario: Stop reply is lost and later service is inactive
- **WHEN** a stop may have been submitted but its original result is unavailable and a separate read later observes inactive
- **THEN** both companions show current inactive state separately while preserving the unconfirmed original and offering no automatic retry or readiness claim.

#### Scenario: Old cancellation arrives after a newer operation
- **WHEN** a stale timer, cancellation or finalizer executes after its original ownership ended
- **THEN** it cannot signal the remote service, release another owner's guard or restore a late view.

### Requirement: Closed shared host boundaries preserve maintenance and native ownership
Both actual factories SHALL enforce strict bounded action-specific requests/results, current and retained identity relationships, shared maintenance ownership, observation quiescence and renderer generation fences. Only reduced OS status and opaque original references SHALL reach the renderer. Private unit/process/path/runtime/lease/provenance details SHALL remain privileged. Existing maintenance and native owners SHALL retain independent guards; OS stop success SHALL NOT be promoted to a general quiescence or native-restoration grant.

#### Scenario: Another maintenance operation owns the host
- **WHEN** Stop review or confirmation encounters an active owner
- **THEN** Busy performs no competing dispatch, invalidation or cancellation, preserving earlier uncertainty in every capability.

#### Scenario: Malformed or contradictory public reply
- **WHEN** a result contradicts its action, selected original connection/boot, allowed current observation or retained history
- **THEN** both host bridges and the shared controller refuse the complete result without clearing a possibly submitted original or leaking private metadata.

### Requirement: Reciprocal notebook archive maintenance ownership
The Stop controls SHALL share the existing maintenance owner with notebook archive controls. Either lane SHALL refuse conflicting active work without side effects and invalidate the other lane's idle review before new work. Retained lookup SHALL neither dispatch nor invalidate an unrelated review, and each lane SHALL preserve the other's uncertain history. Production native qualification registries SHALL remain empty until their separate native qualification is complete.

#### Scenario: Notebook and Stop contend
- **WHEN** either lane owns an invocation or replaces the other lane's idle review
- **THEN** both host factories and the actual shared UI preserve Busy exclusion, exact draft clearing and current owner/epoch cancellation without granting native Stop qualification.

### Requirement: Positive typed Stop-hook evidence

The fixed-service sampler SHALL obtain ExecStop and ExecStopPost through explicit
bounded Properties.Get calls using the installed standard client, an admitted
systemd unique owner and the verified loaded object for an already-allowed unit.
It SHALL use the normal fixed system-bus route and explicit reply, no-auto-start,
noninteractive-authorization and method-timeout flags. Ordinary OS socket
activation and ephemeral clients may occur; no zero-infrastructure-effects or
installed-source-attestation guarantee is implied.

The private service DTO SHALL separate the remaining strict textual fields from
two closed typed hook observations. Only two complete positively typed empty
arrays with valid currentness brackets SHALL satisfy the empty-hook predicate.
Omitted text, missing observations, nonempty arrays, malformed or incomplete
replies, drift, failed status or bounds SHALL refuse without substituting empty
strings or retrying through another candidate profile. Every command in a
nonempty array SHALL be validated before classification. Raw hook commands,
arguments, errors, private bus identifiers and response hashes SHALL NOT enter
retained facts or logs.

Every new read SHALL share the original product deadline, caps and observation
scope. Repeated samples SHALL read hooks afresh, and matching samples SHALL NOT
be treated as atomic configuration/invocation custody. The private sample digest
SHALL include reduced typed evidence, with matching Python/JavaScript encoding.
Public requests/results, the fixed Stop command, pre-submission qualification and
post-submission uncertainty semantics SHALL remain unchanged. Both production
qualification registries SHALL remain empty until separate target, lifecycle and
recovery qualification; historical metadata alone SHALL NOT enable Stop.

#### Scenario: Text omission and positively typed emptiness
- **WHEN** the remaining textual projection is complete and both current hook replies are complete typed empty arrays under matching original context
- **THEN** only the private hook evidence predicate is satisfied; no textual value is invented and no production tuple or Stop authority is created.

#### Scenario: Missing, nonempty or unverified hook observation
- **WHEN** either hook is absent, nonempty, malformed, incomplete, stale or outside its bounds, including a malformed later array member
- **THEN** admission refuses without raw value disclosure, default emptiness, alternate route, profile-loop retry or Stop submission.

#### Scenario: Currentness or deadline changes
- **WHEN** bus, owner, reported PID1, loaded unit, boot, client identity, repeated sample or original deadline no longer matches
- **THEN** the original typed query group stops and cannot be resumed or reused to authorize another operation.

#### Scenario: Complete typed evidence without shutdown qualification
- **WHEN** source fixtures or an actual metadata observation satisfy the typed hook predicate but production shutdown qualification is absent
- **THEN** Stop remains disabled and actual native cancellation/recovery acceptance remains unfinished.

### Requirement: Compatible metadata collection preserves evidence precision
Fixed-path metadata collection SHALL use the common `stat -c` interface with
literal internal newlines and one utility-supplied final newline. The existing
numeric identity, nanosecond timestamp, offset, no-follow and parent checks SHALL
remain strict. Optional absence SHALL require exit1, empty stdout and an exact
qualified GNU or BusyBox C-locale missing-file diagnostic for the same operand.
No parser repair, precision reduction, fallback command or production enrollment
SHALL follow from compatibility correction alone.

#### Scenario: Supported utility returns complete metadata
- **WHEN** GNU or BusyBox returns the existing complete three-line metadata frame
- **THEN** the unchanged metadata parser preserves both full nanosecond timestamps and the existing file identity checks.

#### Scenario: Utility output is unsupported or ambiguous
- **WHEN** output has literal escape characters, wrong precision, extra newlines, partial bytes, permission failure, an unexpected status or a different missing-file diagnostic
- **THEN** the original observation refuses without interpreting it as absence or trying a substitute command.

### Requirement: Ordinary Stop alias evidence binds the installed target
The host SHALL limit private ordinary alias evidence to the one compiled layout.
It SHALL bind the fixed ExecStart argument and resolved executable
separately, and require protected literal-link, target, process and parent
identity evidence across both private brackets. The alias evidence SHALL
participate in the private digest only when present. The public contract and
existing direct and resident evidence SHALL retain their exact shapes.
Production profile admission remains empty.

#### Scenario: Exact alias is a candidate only

- **WHEN** the protected alias, target, process, invocation and both brackets match the immutable candidate tuple
- **THEN** the host may match the ordinary candidate and the production gate still refuses submission.

#### Scenario: Alias, process or bracket drift

- **WHEN** the literal, parent protection, target metadata, argv, executable identity or any bracket differs or is unavailable
- **THEN** the host refuses the candidate without fallback to a resident layout or Stop submission.

### Requirement: Ordinary executable identity and digest are sampled together
Each ordinary capture SHALL establish the fixed protected installed executable
and the running executable as the same full stat tuple, including link count.
The host SHALL hash the proc executable once within the opening and closing
identity checks, preserve the independent closing process sample, and collect
fresh evidence in both captures of both Begin and Confirm. The resident collector,
public contract, immutable qualified digest comparison and deadlines SHALL remain
unchanged.

#### Scenario: Executable or process evidence changes

- **WHEN** either path or process identity, parent or alias chain, full metadata, PID start ticks, or captured executable digest differs
- **THEN** the ordinary candidate refuses before mutation under the existing deadline.
