## ADDED Requirements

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
