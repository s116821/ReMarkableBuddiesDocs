## ADDED Requirements

### Requirement: Explicit Writer saves from an admitted original PDF page

With the stock PDF qualification feature enabled, an explicit Writer save from an admitted annotated original PDF page SHALL use the existing configured destination path in ordinary and selected mode. A current-page save SHALL use the captured original printed page and its saved ink. A circled save SHALL use only the admitted region of that composite. A request to draft grants no permission to export.

#### Scenario: Save after leaving the original page

- **WHEN** Buddy has confirmed the bound conversation and generated a draft from the exact original PDF page or admitted region for an explicit save
- **THEN** export SHALL use that draft and its original source, even if another page is in the foreground
- **AND** Buddy SHALL confirm the original document, page mapping and qualified layout, PDF bytes, and saved ink before export admission and again before a destination write. Selected saves SHALL retain the existing Worker and write-ownership checks.

#### Scenario: Original source changes before a destination write

- **WHEN** Buddy cannot confirm the original saved source at either export boundary
- **THEN** Buddy SHALL retain the draft and make no destination write.

#### Scenario: Destination delivery is uncertain

- **WHEN** a write may already have reached the destination
- **THEN** Buddy SHALL preserve the original draft and follow the existing reconciliation outcome.
