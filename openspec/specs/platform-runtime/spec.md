# platform-runtime

## Purpose

Describe the implemented platform runtime contracts, initially baselined from v0.1.4. Known gaps are explicit and require a later change delta to alter.
## Requirements
### Requirement: Runtime startup and configuration
The executable SHALL parse arguments before normal .env/configuration resolution. Fixed one-shot prepared export and personalization maintenance SHALL dispatch before dotenv, normal credential/model/device or sync startup; personalization SHALL require explicit existing REMARKABLE_BUDDIES_CONFIG and follow its bounded maintenance contract. Normal and simulator paths SHALL load optional .env after one-shot dispatch. Normal configuration SHALL default to model gpt-5.6-terra and corner LR (lower-right), and support --api-key with OPENAI_API_KEY fallback and --base-url with OPENAI_BASE_URL fallback. Explicit CLI values SHALL take precedence, followed by existing relevant environment overrides, validated nonsecret versioned file configuration, then existing defaults. Model/corner parser defaults SHALL NOT mask an intended file setting when no explicit CLI value was supplied. Selected secrets SHALL remain separate from ordinary configuration. Normal configuration, owned storage and credential validation SHALL complete before device initialization; absent/blank selected credentials or invalid configuration SHALL fail without printing values. Inspection-only startup SHALL return before .env loading, credentials, Store/runtime/provider/sync/device initialization; its configured nonsecret path SHALL use the existing REMARKABLE_BUDDIES_CONFIG environment selection. Scripted simulation SHALL retain its isolated path before normal storage/credential/sync initialization. Personalization disk readback SHALL NOT claim running-runtime reload or Reader/Writer application. Source: REM6/REM28/REM34/REM36/REM42/REM53; src/main.rs, src/config.rs, shared-storage and personalization-config-contract.

#### Scenario: Normal initialization
- **WHEN** usable normal configuration and device access are available
- **THEN** the runtime initializes validated local storage and cache/capture/input, preserves the existing 1000 ms device-startup wait, then waits for triggers in its continuous loop

#### Scenario: Missing or blank credentials
- **WHEN** no usable selected credential is supplied
- **THEN** startup fails before device initialization with a value-free error

#### Scenario: File configuration and explicit overrides
- **WHEN** the file provides model/corner or another supported setting and an explicit CLI or existing environment override is also present
- **THEN** explicit CLI wins first, relevant environment next, and otherwise the validated file setting applies before the unchanged default

#### Scenario: Offline scripted simulation
- **WHEN** a scripted --simulate scenario is selected
- **THEN** production credentials/storage configuration and cloud sync are not initialized, preserving its offline fixture-only behavior

#### Scenario: Personalization maintenance before normal startup
- **WHEN** an explicit --personalization-operation is selected
- **THEN** only bounded existing configuration maintenance runs, without normal credential/model/device/sync startup; successful mutation reports verified disk readback and restart-required, not running-runtime activation

#### Scenario: Reader hold without a corner override
- **WHEN** the user has supplied neither a saved corner nor an explicit command-line corner
- **THEN** the one-finger Reader hold uses the lower-right corner, and a simulator scenario without an explicit corner uses the same default

### Requirement: Existing diagnostic flags
The production CLI SHALL expose the existing diagnostic and maintenance options --api-key, --model/-m, --base-url, --trigger-corner, --log-level, --debug-dump and --simulate; --inspect-owned-data; --export-note; --personalization-operation inspect|set|disable|clear; and help/version. Separately specified production selectors SHALL follow their own admission contracts. Unrecognized production flags SHALL be rejected. Personalization maintenance SHALL be exclusive with simulation, normal key/model/endpoint/corner/dump/logging overrides, and SHALL receive mutation JSON only through bounded stdin. Personalization, prepared export and owned-data inspection SHALL be mutually exclusive. Inspection SHALL reject simulation and explicit normal key/model/endpoint/corner/dump overrides, while allowing logging control. Simulation SHALL reject explicit normal key/model/endpoint/corner/dump overrides, while allowing logging control. Screenshot-only and one immediate native iteration SHALL remain available as explicitly built diagnostic examples using production components, outside the production CLI and distributed archives. Source: REM6/REM22/REM34/REM42/REM53; src/main.rs and personalization-config-contract.

#### Scenario: Image dump configuration
- **WHEN** --debug-dump is present
- **THEN** image dumps are enabled; otherwise READER_BUDDY_DEBUG_DUMP true/1 enables, absent/false/0 disables, and invalid values fail before device initialization.

#### Scenario: Offline scenario
- **WHEN** --simulate selects a scripted scenario
- **THEN** it executes without real devices or credentials and preserves exact declared workflow assertions; scenario live mode remains explicit.

#### Scenario: Bounded development tools
- **WHEN** the screenshot example is invoked with its output path
- **THEN** it captures without input initialization or credentials; the separate reader_once example runs one immediate production iteration using environment credentials and default model/corner.

#### Scenario: Personalization selector isolation
- **WHEN** personalization maintenance is combined with a normal runtime override
- **THEN** argument parsing refuses rather than ignoring the extra operation or starting the runtime

### Requirement: Logging and service lifecycle
The runtime SHALL use env_logger with millisecond timestamps. --log-level SHALL validate off/error/warn/info/debug/trace and override RUST_LOG; absent explicit control SHALL use RUST_LOG, otherwise info globally and debug for Reader Buddy application targets. No dedicated debug enable toggle SHALL be required. The supplied service SHALL retain /opt/bin/reader-buddy from /home/root, its protected environment file, journal output and five-second restart-on-failure policy. Source: REM14/REM34; src/main.rs; cicd/deploy/reader-buddy.service.

#### Scenario: Useful diagnostics by default
- **WHEN** no explicit logging override is set
- **THEN** Reader Buddy debug messages are enabled while dependency debug messages are disabled, and image dumps remain independently opt-in.

#### Scenario: Service configuration
- **WHEN** the supplied unit is used
- **THEN** it reads /home/root/.config/reader-buddy/environment and orders after home.mount, xochitl.service and network-online.target.

#### Scenario: Debug data exposure
- **WHEN** default debug diagnostics are emitted
- **THEN** logs may include question/answer and parsed model text but explicit request diagnostics exclude authorization headers and entire image-bearing request bodies; page images are saved only with dump opt-in.

### Requirement: Implemented product boundary
The application SHALL process independent Reader Buddy iterations on real devices or the maintained simulator and provide generic local storage/configuration and opt-in Drive record-sync infrastructure. It SHALL NOT yet claim Writer Buddy, follow-up conversation history, document retrieval, external search tools, domain-level persistent subject memory or handwriting learning, or native answer-page creation merely because their storage adapters exist. Source: REM36 infrastructure scope and owning follow-up issues; src/main.rs, src/workflow/orchestrator.rs and src/storage/.

#### Scenario: New question after previous answer
- **WHEN** another Reader iteration starts before the conversation feature is implemented
- **THEN** model content is still rebuilt from the current page rather than claiming a retained conversation or document corpus

#### Scenario: Generic persistence is not a domain feature
- **WHEN** a synthetic memory or handwriting envelope passes storage/sync tests
- **THEN** evidence describes the infrastructure only and does not claim REM-24 or REM-26 behavior is implemented

### Requirement: Git-derived application version
The CLI version SHALL derive from Git history through maintained semantic tooling
and vergen-gitcl, never an independently maintained Cargo package version.
A controlled candidate build SHALL require full clean history and exact frozen
candidate tag/version and source SHA; it MAY precede remote tag creation.
Its embedded value alone SHALL NOT grant official publication or native trust.
An existing published-tag build SHALL additionally verify the actual tag/SHA.
Only the final release job after all build/artifact integration gates SHALL create
the official tag and publish those exact already-tested bytes. Development or
unavailable metadata SHALL be explicit. Source: REM-56 superseding REM-30 order.

#### Scenario: Official tagged build
- **WHEN** an existing published-tag build checks out its verified release tag
- **THEN** --version and package provenance report that tag's semantic version and exact source SHA.

#### Scenario: Verified candidate before publication
- **WHEN** controlled CI builds a frozen clean candidate before the remote tag exists
- **THEN** both target artifacts report the frozen candidate version and integration consumes those bytes; only later successful final tag/release proof establishes publication eligibility.

#### Scenario: Missing or conflicting official metadata
- **WHEN** candidate/published metadata has shallow or missing history, dirty source, conflicting profiles/overrides or wrong source/tag identity
- **THEN** the build refuses instead of substituting a manifest version or misleading release identity.

#### Scenario: Development build
- **WHEN** a build has neither valid controlled candidate nor verified published-tag metadata
- **THEN** --version identifies development or unavailable Git state explicitly.

### Requirement: Read-only storage CLI route
Runtime SHALL provide `--inspect-owned-data` as an inspection-only route that
returns a versioned report before Store/runtime/provider/sync/device initialization.
It SHALL preserve normal Reader argument behavior, reject conflicting execution
overrides and never perform service or native-document operations for inspection.

#### Scenario: Inspection is distinct from Reader startup
- **WHEN** the real application is invoked for data inspection with missing provider credentials or an unavailable Store
- **THEN** it reports the inspection state without starting the Reader, creating data or resolving credentials, and preserves the existing normal startup behavior on later ordinary invocation.

### Requirement: Explicit selected Reader startup and historical handling
An explicitly configured selected Reader runtime SHALL use the existing shared Store/admission and selected refusing Workflow, and SHALL resolve unsupported committed SDK acquisition before model credentials, provider, sync or native device startup. It SHALL NOT downgrade to ordinary legacy acquisition or initialize an absent selected scope. One-shot historical inspection/recovery SHALL retain immutable provenance and grant no live context or effect authority.

#### Scenario: SDK native acquisition remains unsupported
- **WHEN** explicit selected startup uses the committed unqualified SDK platform
- **THEN** it SHALL report the typed unsupported capability without constructing ordinary RealDevice, invoking a model, publishing a pending intent or touching the tablet.

#### Scenario: Exact historical request recovery
- **WHEN** an explicitly supplied original PendingIntentRequest matches a validated historical publication
- **THEN** recovery SHALL return only its original historical acknowledgment/provenance, even if current SDK acquisition is unsupported, and SHALL NOT allocate new IDs, mint ReaderContext or replay an effect.

#### Scenario: Invalid selected startup metadata
- **WHEN** generic storage accepts a selected snapshot but strict conversation schema or chronology validation fails, or the opened Store contains unavailable commits
- **THEN** startup SHALL report unavailable without adapter-capability data, under the existing shared admission and cumulative read allowance.

#### Scenario: Availability before an active request
- **WHEN** startup needs to report the selected refusing transport's availability before a Reader request exists
- **THEN** it SHALL inspect typed availability without invoking acquisition or interpreting a request-guard failure as unsupported capture, and actual request acquisition SHALL retain its guards.

#### Scenario: Persisted mode before runtime construction
- **WHEN** an existing Store has an explicit nonlocal or contradictory publisher mode
- **THEN** startup SHALL validate the actual mode before credentials/model/device construction and refuse an unsupported or mismatched runtime without ordinary all-history fallback; unconfigured compatibility and local-only data access SHALL remain distinct from shared authority.
- **AND** with no `reader.selection`, the actual CLI SHALL exit unsuccessfully with empty stdout and a fixed private-data-free diagnostic while retaining early preflight/no-write checks; successful fixed JSON responses remain scoped to selected-config startup and explicit report commands.

#### Scenario: Configured shared receiving lifetime
- **WHEN** a current selected history report consumes data in configured shared mode
- **THEN** it SHALL retain the matched existing shared-mode lease alongside actual domain/Store admission through consumption, without granting provider/root/native permission or treating local data leases as mode guards.

### Requirement: Selected history command routing
The executable SHALL support --conversation-operation inspect|context|recover-pending with required --conversation-input FILE. Exact-dash inspect and ordinary prepare/apply/status SHALL retain their existing stdin contract. Selected context and recovery SHALL accept only a bounded file. Input errors SHALL remain within the selected operation family. Selected history maintenance SHALL dispatch before dotenv and ordinary credential, model, sync or device initialization. It SHALL be mutually exclusive with other one-shot selectors, and SHALL reject simulation and normal provider/runtime/logging overrides. Current inspection SHALL retain its existing sealed, budgeted and leased output contract; historical recovery SHALL return only original custody and grant no new effect authority.

#### Scenario: Competing history selectors
- **WHEN** history maintenance is combined with another one-shot selector in either argument order
- **THEN** argument parsing SHALL refuse before dispatch with no JSON report or owned-file mutation.

#### Scenario: Context without a tokenizer
- **WHEN** the history context command has no qualified provider tokenizer
- **THEN** it SHALL report choice-needed without inventing token counts or emitting model-ready context.

### Requirement: Isolated first-generation portrait observation
Buddy SHALL recognize reMarkable 1 separately from other models. It SHALL limit first-generation screen and touch observation to the matching ARM Linux board and firmware 3.29.1.0 and validate each interface before use. Observation SHALL grant no native write, service activation, current-page or display-completion authority.

#### Scenario: Read a portrait frame
- **WHEN** the verified first-generation framebuffer reports the supported 1404 by 1872 RGB565 mode with a 2816-byte row stride
- **THEN** capture SHALL return the visible pixels in portrait order without the eight padding bytes per row or a second-generation rotation
- **AND** it SHALL reject a different device, incompatible or changing mode and short frame.

#### Scenario: Detect a lower-right hold
- **WHEN** the verified 32-slot first-generation touch controller reports a single contact on inverted axes 0 through 767 and 0 through 1023
- **THEN** the observer SHALL map seeded and streamed coordinates consistently into the visible portrait area and use the shared two-second hold and release rules
- **AND** it SHALL reject malformed coordinates, lost frames and competing contacts without emitting input.

#### Scenario: Unsupported hardware and output
- **WHEN** an unsupported profile attempts observation or a first-generation device requests generic touch, pen or modifier output
- **THEN** Buddy SHALL refuse the unsupported operation without falling through to another model's device nodes
- **AND** existing supported second-generation and Paper Pro mappings SHALL remain independent.

### Requirement: Bounded first-generation saved source preflight
An explicitly enabled development build SHALL offer an exclusive `--rm1-preflight SECONDS` command before normal Buddy runtime initialization. The command SHALL emit only fixed, content-free results. It SHALL start no service, sync, provider, document mutation or input emission. It SHALL keep the existing installed Reader admission separate.

#### Scenario: Quiet saved snapshot
- **WHEN** the operator requests zero seconds with a verified idle RM1 and a selected portrait best-fit Blank notebook page
- **THEN** Buddy SHALL check the input guard and stock session, render the bounded saved scene in memory, and verify the same saved selection, page order, visit, layout and scene around the render.
- **AND** success SHALL identify a snapshot without claiming a gesture, current view or edit authority.

#### Scenario: Physical Reader release
- **WHEN** the operator requests a wait of one through sixty seconds
- **THEN** Buddy SHALL require the shared lower-right Reader hold, release and quiet input handoff before consuming the saved scene.
- **AND** an expired wait, invalid input, changed selection, unqualified profile or failed render SHALL return no successful observation and SHALL never fall back to a snapshot.

#### Scenario: Imported ink without an explicit scene size
- **WHEN** the RM1 preflight has pinned format 2 portrait content with page size 1404 by 1872, center (0, 936) and scale 1
- **THEN** it MAY use that geometry for an ink-only scene with at least one surviving stroke when the unique version 1 SceneInfo ends immediately after the selection and both visible flags.
- **AND** it SHALL reject missing or conflicting metadata, hidden content, a missing or duplicate SceneInfo, partial size fields and contradictory geometry. Text and mixed scenes SHALL still require their own explicit scene size.

### Requirement: Passive first-generation service inspection
The Linux RM1 development observation build SHALL offer an exclusive `--rm1-inspect-services` command before ordinary startup. It SHALL only inspect the already loaded stock editor and sync companion, without starting, stopping or loading a service, changing a file, reading any notebook, activating a provider or granting launch authority.

#### Scenario: Stable original pair
- **WHEN** both units are active on the verified RM1 firmware and kernel, the pinned files and running images match, and the broker identifies the same live companion
- **THEN** the command SHALL report a fixed, content-free success only after rechecking both process groups, identities, policy, files and owner within a bounded observation interval.

#### Scenario: Uncertain observation
- **WHEN** any required unit is unloaded, missing or changed, or the platform, running process, artifact, broker ownership or deadline check fails
- **THEN** the command SHALL return only a fixed refusal without loading the missing unit or falling back to the RM2 profile.
- **AND** ordinary installed service and recovery admission SHALL remain unchanged.

### Requirement: Isolated first-generation resident rehearsal
Buddy SHALL permit a development-only RM1 example to own the reviewed synthetic offscreen Qt application for one bounded observation through the resident SDK. Its admission SHALL be inaccessible through installed and ordinary launch selection.

#### Scenario: Authenticated synthetic observation
- **WHEN** all three reviewed artifacts match, the dedicated temporary store and session are private, and both the authenticated connection and the owned page view are ready
- **THEN** Buddy SHALL issue exactly one Observe, verify the complete synthetic selection and order, and require a normal verified child exit before fixed success.
- **AND** the rehearsal SHALL never start a companion, use the stock application, consume tablet documents, access provider credentials, send device input or request any SDK effect.

#### Scenario: Refuse uncertainty
- **WHEN** the profile, files, process, endpoint, focus acknowledgement, reply, deadline or shutdown evidence is wrong or incomplete
- **THEN** the example SHALL fail without retry or fallback and retain bounded cleanup for its owned child.
- **AND** no session, page identity, source data or mutable connection SHALL escape the example.

### Requirement: First-generation original service handoff
A development-only rehearsal SHALL allow a separate process to verify the identity of both original RM1 services against a durable private record. The rehearsal SHALL only observe already-loaded units and SHALL confer no control or restoration authority.

#### Scenario: A second process recognizes the original pair
- **WHEN** the first invocation publishes its complete bounded record in a fresh protected stage and the supervisor retains the digest
- **THEN** a separate invocation SHALL verify the exact bytes, stage, boot, age, original process groups, service policy, pinned files and broker owner before reporting an unchanged pair.
- **AND** only the digest and fixed outcomes SHALL leave the private stage.

#### Scenario: Refuse incomplete or changed evidence
- **WHEN** publication would overwrite a file, or the record is missing, malformed, partial, stale, replaced, or mismatched with the supervisor, device or fresh observations
- **THEN** the operation SHALL refuse without modifying prior evidence, starting a unit, sending input or accessing a document.

### Requirement: First-generation local recognition preparation
The RM1 development preflight SHALL prepare the initial Reader and default shared Reader/Writer recognition inputs locally before reporting a successful saved snapshot or physical release. It SHALL retain all preflight source and input checks around the preparation and SHALL neither construct a provider nor submit a request, read credentials, persist page data or perform an export.

#### Scenario: Both initial routes accept the saved portrait page
- **WHEN** a guarded RM1 portrait Blank scene is successfully rendered
- **THEN** the preflight SHALL use the ordinary Blank image preparation to derive one 768 by 1024 overview followed by three overlapping 1404 by 748 detail strips in top-to-bottom order.
- **AND** each local receiver SHALL require exactly one reset, its matching prompt and those same four encoded images in order, without history or additional content.
- **AND** the fixed result SHALL identify both prepared routes and the view count without returning content, selection identifiers or a recognition result.

#### Scenario: Reject incomplete preparation
- **WHEN** any view is absent or malformed, request content is missing, reordered or unexpected, execution is requested, or an existing source or input guard fails
- **THEN** no successful observation SHALL be returned and no external request SHALL be made.

### Requirement: First-generation restart risk and recovery planning
The development inspection and cross-process verification SHALL distinguish the health of both original RM1 services from authority to restart them. Neither interface SHALL issue service jobs, follow a failure dependency, change recovery policy or authorize an experiment.

#### Scenario: A healthy editor has a vendor failure handler
- **WHEN** a fresh observation on the measured first-generation profile confirms both original services and the loaded editor failure dependency
- **THEN** the fixed result SHALL include an explicit restart block while preserving the original-pair identity result.
- **AND** an unknown, missing or inconsistent completion policy on either unit SHALL prevent a successful observation, even if direct failure actions appear inactive.

#### Scenario: Isolated recovery after controller loss
- **WHEN** the development fixture exercises an interrupted handoff
- **THEN** it SHALL reject unsafe or expired admission, keep independent recovery available after admission expires, and model at most one editor start after independent controller termination and complete original group drain.
- **AND** a prior or uncertain start SHALL never be retried, sync SHALL never be started separately, and an incomplete pair or missing broker SHALL not be reported as restored.

### Requirement: First-generation Reader service continuity
The development RM1 Reader observation, service inspection and original-pair verification SHALL reject inconsistent service history even at the first sample. These checks SHALL only observe the loaded services and SHALL confer no restart authority.

#### Scenario: A restarted editor and surviving sync both appear healthy
- **WHEN** either unit reports an automatic restart, a restart count is unavailable or invalid, the two invocations are indistinguishable, or the editor did not demonstrably start before sync
- **THEN** the development observation SHALL refuse the pair even if both units are running and sync still owns the broker name.

#### Scenario: Reader prepares local requests from saved ink
- **WHEN** the developer requests a snapshot or a bounded wait for a Reader release
- **THEN** Reader SHALL capture a qualifying pair before input and require the same loaded services, process groups, policy and sync broker owner across the saved-source and rendering checks.
- **AND** failed continuity, input activity during preparation or an expired wait SHALL prevent success without retry, snapshot fallback, service control or disclosure of source or process details.
