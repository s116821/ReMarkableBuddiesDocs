# Shared Manager personalization editor

## Purpose
Inspect and edit the actual supported personalization configuration over bounded authenticated wired hosts, preserving exact text and distinguishing disk readback from running activation.

## Requirements

### Requirement: Shared actual personalization configuration editing
The Manager SHALL inspect, edit, save, disable and clear the actual supported versioned personalization setting in both browser and Electron through the same bounded fixed-command wired host integration. It SHALL preserve exact valid multiline Unicode text, honor the backend field limits and keep prompts out of routine logs and command arguments. Unsupported or unavailable commands SHALL NOT appear saved or silently fall back to another writer.

#### Scenario: Verified shared edit
- **WHEN** the supported command accepts an exact valid edit and returns consistent current identity, schema, digest and disk readback
- **THEN** both distributions display that verified saved setting without changing its text or unrelated configuration/history.

#### Scenario: Invalid or unsupported edit
- **WHEN** the actual schema/command/text or configured wired host is unavailable, invalid or unsupported
- **THEN** editing refuses with truthful state rather than persisting a fabricated configuration or revealing prompt diagnostics.

### Requirement: Current identity and guarded configuration custody
The Manager SHALL bind mutation to the inspected connection/boot and backend whole-config digest, preserve the backend's lease/CAS and refuse arbitrary paths/commands or unauthorized callers. It SHALL suppress stale UI results, handle contention without automatic retry and distinguish cancelled/unknown commit outcomes from proved nonmutation.

#### Scenario: Configuration or tablet changes
- **WHEN** the config digest, wired identity, boot or request generation changes during an edit
- **THEN** stale success is refused and a fresh supported inspection is required before another guarded mutation.

#### Scenario: Timeout after possible commit
- **WHEN** mutation transport is cancelled or times out after the backend may have committed
- **THEN** the Manager reports outcome unknown and uses fresh verified inspection rather than claiming no write or repeating the write automatically.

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
