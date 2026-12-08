# Manager foundation

## Purpose

Describe the implemented shared Angular browser/Electron foundation and independent
release policy. This bounded REM-21 capability does not deliver REM-41 tablet
installation/updates or REM-42 configuration/data management. Semantic release
behavior preserves REM-30 and reserves the 1.0 gate for REM-35.

## Requirements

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

### Requirement: Restricted desktop boundary
Electron SHALL isolate and sandbox the renderer, disable Node integration, deny
unexpected navigation/popups/permissions, and expose foundation host identity plus
only separately specified narrow host capabilities. Arbitrary command IPC SHALL
remain unavailable. Neither distribution SHALL connect to a Buddy service API.

#### Scenario: Renderer inspects privileged capabilities
- **WHEN** the foundation screen executes in Electron
- **THEN** Node require/process and arbitrary command IPC are unavailable.

### Requirement: Independent semantic release policy
Manager SHALL derive official versions from immutable Git tags on application
squash commits using maintained semantic tooling. Pure documentation merges SHALL
create no tag or application build. UI releases SHALL not trigger Rust builds.

#### Scenario: Documentation-only merge
- **WHEN** only explicitly classified documentation paths change
- **THEN** required PR checks finish and main skips application compilation and tags.

#### Scenario: Relevant semantic change
- **WHEN** a scoped feat, fix, maintenance or breaking application commit is processed
- **THEN** semantic tooling computes the version from actual history; docs titles
  concealing code are rejected and major 1+ publication is blocked pending REM-35.

### Requirement: Exact source and recoverable artifacts
Manager SHALL freeze a read-only candidate version and source SHA, build its
browser/desktop artifacts, and test those exact bytes before final tagging or
publication. Its one final main-only release job SHALL reuse their verified
inventory/digests. Recovery SHALL not replace tags, overwrite differing assets,
rebuild substitutes or convert a failed/skipped predecessor into a successful gate.
Source: REM-56 superseding earlier tag-before-build ordering.

#### Scenario: Release interruption and retry
- **WHEN** build, integration or final upload is interrupted
- **THEN** failed predecessors create no new official tag/release; final-job recovery verifies the exact candidate/source/artifacts and retained matching bytes before publication.

### Requirement: Public central workflow
All Manager OpenSpec artifacts and workflow skills SHALL reside in Docs, with
linked implementation PRs, exact revision evidence and coordinated merge order.
Public setup and checks SHALL not require private integrations or a tablet.

#### Scenario: Public contributor builds Manager
- **WHEN** a contributor follows the central guide with a normal public clone
- **THEN** pinned setup and host/release tests are runnable with documented tools.

### Requirement: Sandboxed Ubuntu desktop package

The official Manager release SHALL offer a separate Linux x64 Debian package that launches the existing Electron desktop application with Chromium sandboxing on supported Ubuntu hosts.

#### Scenario: Install the official Ubuntu desktop package

- **WHEN** an operator installs the Debian package from the verified release download on Ubuntu 24.04
- **THEN** the package manager SHALL install a root-owned, non-user-writable Manager application and Chromium sandbox helper
- **AND** Manager SHALL start under the desktop user while retaining Chromium sandboxing and its existing renderer security options

#### Scenario: Read an enrolled wired tablet through the installed desktop app

- **WHEN** the operator uses Read tablet state with an enrolled USB-connected reMarkable
- **THEN** Manager SHALL use the existing wired inspection path and show the observed tablet
- **AND** Disconnect SHALL clear the observed tablet without changing its data

#### Scenario: Inspect existing release bundles

- **WHEN** an operator verifies a Manager release with its published manifest
- **THEN** the browser, Windows and Linux ZIP assets SHALL retain their tag, source and hash verification
- **AND** the release publisher SHALL verify the separate installer against the digest of the integration-tested build before publication

### Requirement: Buddy provider connections belong to the selected tablet

The tablet SHALL own persistent third-party credentials, provider requests, renewal, provider status and backup or synchronization checks. Both Manager editions MAY facilitate explicit browser consent for the selected, verified tablet through a supported operation. Manager SHALL obtain provider status only from that tablet and SHALL invalidate current status when that connection ends. Manager SHALL have no independent Buddy provider grant or direct provider polling and SHALL keep its existing fixed host transport and renderer trust boundaries.

#### Scenario: No current tablet

- **WHEN** the selected tablet is disconnected or unavailable
- **THEN** Manager SHALL prompt the user to reconnect and SHALL make no provider request or claim of current provider connection.

#### Scenario: Connected consent and status

- **WHEN** the connected tablet exposes a supported provider operation
- **THEN** Manager MAY facilitate consent and SHALL display the sanitized outcome reported by that tablet while the selection remains current.
