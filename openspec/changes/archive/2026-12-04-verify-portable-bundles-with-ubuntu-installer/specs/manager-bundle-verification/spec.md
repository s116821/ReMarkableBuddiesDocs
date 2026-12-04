## ADDED Requirements

### Requirement: Verify portable bundles when a separate Ubuntu installer is published

The Manager download host SHALL verify and retain the three portable ZIPs and their provenance when the same official Manager release also offers one `manager-linux-x64.deb`. The installer is a separate download. Its release identity and metadata SHALL be consistent across the download. The portable receipt SHALL cover only the four files actually downloaded.

#### Scenario: A Manager release offers both Linux formats

- **WHEN** an operator downloads the portable bundle from a verified release with the optional installer
- **THEN** both Manager editions verify the same four files as on a ZIP-only release and make no installer download or installation request

#### Scenario: The release inventory is ambiguous or changes

- **WHEN** a required file is missing, an unexpected or duplicate asset appears, or the installer's identity, URL, size or digest is invalid or changes between observations
- **THEN** the host refuses completion and produces no successful receipt
