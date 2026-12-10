## ADDED Requirements

### Requirement: Ordinary Reader conversation deletion excludes attributed memory

Ordinary Reader SHALL exclude a stored fact from future answer context when positive retained Store evidence links its provenance to a deliberately deleted conversation. Deleting only a native Buddy page SHALL preserve its conversation's contextual eligibility. This check SHALL preserve saved facts and independently sourced memory.

#### Scenario: Independent memory remains eligible

- **WHEN** the user deliberately deletes an ordinary conversation from Buddy's Store, and a fresh Reader request matches both a fact attributed to that conversation and an independent fact
- **THEN** ordinary Reader SHALL omit the attributed fact from the model request and SHALL evaluate the independent fact under the existing retrieval rules.
