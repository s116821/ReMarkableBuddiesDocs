# Generation4 owned-data inspection

## Purpose

Describe the separate lossless notebook-inclusive owned-data observer and its bounded read-only disclosure. Runtime, cleanup, restore and native readiness remain separate.

## Requirements

### Requirement: Explicit successor observer preserves released reports
The component SHALL expose the existing bounded v3 inspection route before runtime startup for formats 1 through 4 and ordinary format 6 notebooks with a verified source-target origin. It SHALL preserve the original selector and report 1 and 2 restrictions. Inspection SHALL NOT create, adopt or repair storage.

#### Scenario: Old and new request paths
- **WHEN** a legacy inspection or explicit v3 inspection is requested
- **THEN** only its defined version is emitted and no Reader, provider or device activity starts
- **AND** legacy reports continue to refuse newer notebook formats

#### Scenario: Inspect an ordinary notebook after source capture
- **WHEN** a current or retained format 6 notebook has matching completed preparation, owner, generation, inherited features and contract evidence
- **THEN** the observer reports format 6 and counts each owned path once using the existing access and work limits
- **AND** the current capabilities must match the current generation and source-target records stay in their existing domain totals

#### Scenario: Unknown or unsupported origin
- **WHEN** a generation is shared, has an unverified restore history or lacks consistent evidence of a completed ordinary preparation
- **THEN** no complete total is published and the observer leaves the store unchanged

### Requirement: Complete metadata accounting grants no mutation authority
The observer SHALL hold existing-only read custody through bounded output, validate
current/retained feature composition, account exact notebook metadata and descriptor
references without archived-media/original-document/credential-file reads, and preserve nonadditive
references. Every count SHALL be observed or explicitly unknown; overflow/bounds/
changed/foreign state SHALL withhold complete totals. Source: existing file/lease
accounting and delivered Source3/Conversation3descriptors.

#### Scenario: Mixed generations and shared source media
- **WHEN** generation4and older retained history share repeated descriptor references
- **THEN** each stored generation/path is charged once, notebook metadata remains a nonadditive subset, and no call/liveness/media-integrity/native-ready claim follows.

#### Scenario: Missing or changed feature and partial traversal
- **WHEN** required metadata/media is missing, unsupported, unsafe, changed or beyond a declared bound
- **THEN** inspection retains only observed facts, emits explicit issues/unknown totals and leaves all files unchanged without recovery or repair.

### Requirement: Lossless versioned counters and closed disclosure
Report3 SHALL use the exact closed schema and canonical unsigned decimal counters,
null unrepresentable byte aggregates, finite UTF-8/framing limits and strict status/
completeness invariants. It SHALL expose no protected content and SHALL keep backup,
restore, sync, provider and native readiness separate. Source: report1/2exclusions
and cross-host safe counter requirements.

#### Scenario: Large bytes and invalid numeric spellings
- **WHEN** a valid u64count exceeds JavaScript's exact-number range or a counter uses exponent/fraction/sign/overflow spelling
- **THEN** the valid count remains exact through both hosts and malformed input refuses rather than rounding into a healthy value.
