## MODIFIED Requirements

### Requirement: Saved setting and running activation are distinct

Manager SHALL show a verified personalization save as saved on the tablet, and distinguish the receiving Buddy’s next-request behavior from evidence that a particular answer has used the setting. The browser and Electron editor SHALL remain compatible with the existing version-1 report and accurately describe older services that require a restart. Disable and clear SHALL keep their existing field semantics. Saving a preference SHALL NOT restart a service or alter history or learned data.

#### Scenario: Verified save

- **WHEN** the user saves, disables or clears a preference and Buddy verifies the disk revision and value
- **THEN** the existing editor confirms the save and gives the applicable timing for compatible versions without claiming any in-flight answer changed

#### Scenario: Older installation

- **WHEN** an updated Manager connects to a version that only reads settings at startup
- **THEN** the editor accepts its original receipt and displays its restart requirement without changing service state

#### Scenario: Only the saved file is verified

- **WHEN** Buddy confirms the write and readback but reports `unverified` for its use by a running service
- **THEN** Manager confirms the saved setting without describing when a running Buddy will use it

#### Scenario: Older Manager connects to an updated Buddy

- **WHEN** the caller omits the fixed next-request opt-in
- **THEN** it continues to receive the version-1 stopped-service save and occupied-Store refusal it understands, and a write cannot succeed behind an unsupported reply

#### Scenario: Uncertain or refused save

- **WHEN** the save is refused or Manager cannot confirm whether a mutation completed
- **THEN** the editor preserves that distinction and does not label the preference as saved or used by the running service
