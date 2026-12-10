## Why

Ordinary Reader can still retrieve saved facts attributed to a conversation after a deliberate Store deletion. Deleting only the Buddy page leaves its conversation eligible for relevant context.

## What changes

- Exclude facts with positive provenance to a deleted conversation from future ordinary Reader answer requests.
- Preserve saved fact records and independently sourced facts, including standalone user-authored memory.

## Capabilities

### Modified capabilities

- `subject-memory`: apply conversation deletion to ordinary Reader contextual eligibility.

## Impact

Buddy ordinary Reader receiving and the existing subject-memory Provider. The Manager transport and deletion operations are outside this change.
