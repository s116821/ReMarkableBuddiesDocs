## MODIFIED Requirements

### Requirement: Original-bound ordinary historical deletion

The Linux producer SHALL expose a separate strict prepare/apply/status interface for logical deletion of one settled ordinary conversation, with an inspect preview that grants no authority. It SHALL bind exact Config/roots, actor, generation, ordinary mode, complete supported target history and root/binding heads in a closed version-one intent. Settled interpreted user requests SHALL be admitted through exact exchange/terminal-assistant evidence without rewriting the user turn. Supported target history includes a schema-two ordinary Reader ResidentCapture only when its decoded identity and provenance validate against the same settled ordinary conversation. The existing ordinary binding admission applies. Selected history, other unsupported record shapes, conflicts, and unfinished or uncertain state SHALL refuse without mutation except for the bounded locally submitted reply case below.

#### Scenario: Settled ordinary target

- **WHEN** a supported settled conversation is explicitly selected under an original valid intent
- **THEN** only its root and optional historical binding may be tombstoned atomically with one exact historical receipt, preserving all history, source images, export associations, original documents and native pages

#### Scenario: Unsupported or changed target

- **WHEN** eligibility, complete heads, original bytes, generation, Config or mode no longer match
- **THEN** the producer refuses without a partial transaction, repair, purge or remote action

#### Scenario: Local submission without confirmed save

- **WHEN** retained ordinary Reader history proves the historical reply was locally submitted, save remains unconfirmed, and supported stock metadata positively proves deletion of the exact authoritative bound answer page
- **THEN** the same conversation may be logically removed only through fresh Inspect and Prepare followed by deliberate Confirm of the original intent. Any subsequent Status SHALL acknowledge only the exact original receipt. Its retained reply SHALL keep its recorded delivery state without promotion to Completed
- **AND** a changed target, a merely missing page, DeviceUncertain delivery, or an active record remains ineligible for this exception

#### Scenario: Deliberate removal of a confirmed orphan

- **WHEN** discovery identifies a settled ordinary Reader conversation whose bound page was explicitly deleted, and the user selects that conversation and completes fresh Inspect, Prepare and deliberate Confirm
- **THEN** the existing operation can remove that conversation logically, and the exact original receipt acknowledges the result
- **AND** discovery and preview preserve the original until explicit removal, and the removal preserves another conversation and the deleted conversation's retained records
