## ADDED Requirements

### Requirement: Shared Reader respects retained ordinary history deletion

When an admitted selected memory fact has verifiable provenance in an ordinary conversation, shared Reader SHALL exclude that fact from answer context if the retained ordinary Store proves the conversation was deliberately deleted. The selected memory fact and its provenance SHALL remain stored. A selected record, an absent page or an unresolved citation alone SHALL NOT authorize suppression.

#### Scenario: An attributed fact explicitly enters selected memory

- **WHEN** an ordinary saved fact is explicitly published in selected memory with its verifiable ordinary provenance and a later Reader query matches it
- **THEN** page removal alone leaves it eligible for context, and a verified deliberate deletion of the ordinary root excludes it while independently sourced memory remains eligible

#### Scenario: Provenance is unresolved

- **WHEN** a selected fact only quotes a conversation ID without verified ordinary provenance, or the selected records alone indicate deletion
- **THEN** the ordinary deletion filter leaves the fact eligible for normal selection
