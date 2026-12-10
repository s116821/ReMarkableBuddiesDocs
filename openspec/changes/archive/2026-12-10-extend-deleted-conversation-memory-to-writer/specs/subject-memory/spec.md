## RENAMED Requirements

- FROM: `### Requirement: Ordinary Reader conversation deletion excludes attributed memory`
- TO: `### Requirement: Ordinary conversation deletion excludes attributed model context`

## MODIFIED Requirements

### Requirement: Ordinary conversation deletion excludes attributed model context

Ordinary Reader answers and ordinary Writer generation and refinement, including whole-notebook Writer, SHALL exclude a stored fact from fresh model context when positive retained Store evidence links its direct conversation provenance or its source-only provenance to a deliberately deleted conversation. Deleting only a native Buddy page SHALL preserve its conversation's contextual eligibility. Saved memory facts and raw inspection SHALL remain available under their existing rules, and selected/shared model-context behavior SHALL remain unchanged.

#### Scenario: A deleted Buddy page leaves its history available

- **WHEN** the user deletes only the native Buddy page and a fresh ordinary Reader or Writer request matches an attributed fact from the retained conversation
- **THEN** the normal model-context retrieval rules SHALL still evaluate the fact.

#### Scenario: Independent memory remains eligible after deliberate history removal

- **WHEN** the user deliberately deletes an ordinary conversation from Buddy's Store, and a fresh ordinary Reader answer or Writer generation or refinement matches direct and source-only facts attributed to that conversation and an independent fact
- **THEN** the receiving Reader or Writer SHALL omit the attributed facts from model input and SHALL evaluate the independent fact under the existing retrieval rules, even if it has the same claim.
