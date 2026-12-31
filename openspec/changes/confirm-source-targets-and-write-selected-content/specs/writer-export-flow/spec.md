## ADDED Requirements

### Requirement: Target-specific note scope and About
Writer SHALL retain a logical document-plus-stable-target scope distinct from page/notebook, exact regional source revision and escaped About in its prepared/exported body. Later Refine/Export SHALL reuse existing deliberate identities/recovery and backend correlation; retarget SHALL not update an unrelated target note.

#### Scenario: Two targets in one document
- **WHEN** two distinct targets are generated and one later refined/exported
- **THEN** their note correlations remain independent and original unknown effects are not retried.

### Requirement: Explicit handwritten Save in a Shared notebook

Buddy SHALL use the configured note destination only for an explicit Save of the current page or one clearly identified circled selection. It SHALL retain the draft and report the save outcome on the bound conversation page, including when only a short notice fits.

#### Scenario: Save to the associated note or a separate note

- **WHEN** the installed Shared gesture yields an explicit Save and a fresh Writer draft in the verified new or reused conversation
- **THEN** the existing selected export SHALL use the source page or the exact circled footprint and honor a request for a separate note
- **AND** a disabled or unavailable destination SHALL leave the draft in Buddy without reporting export success

#### Scenario: No permission to send

- **WHEN** the user requests only a draft, the target or Save intent is ambiguous, the binding no longer matches, or the publication is replayed
- **THEN** Buddy SHALL NOT send a note or substitute the whole page for a missing circle
