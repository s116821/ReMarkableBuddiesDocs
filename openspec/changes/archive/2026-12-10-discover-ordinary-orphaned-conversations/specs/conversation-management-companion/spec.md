## ADDED Requirements

### Requirement: Connected companions identify confirmed orphaned conversation rows

Both connected Manager companions SHALL label a row as having a deleted Buddy page only when a complete validated `ordinary-confirmed-deleted-pages` report for the current wired identity includes that conversation. They SHALL clear these labels on disconnect or identity switch. They SHALL preserve the existing ordinary list and explicit single-ID deletion flow when an older producer lacks this discovery or discovery is unavailable. The labels SHALL grant no removal authority.

#### Scenario: User chooses a confirmed row

- **WHEN** a complete current report identifies a row and the user selects that row
- **THEN** the companion uses that single conversation UUID for its existing workflow, which requires fresh Inspect and Prepare and deliberate Confirm before any backend removal

#### Scenario: Discovery is unsupported, unavailable or stale

- **WHEN** the companion uses an older producer, receives an invalid or refused result, or the connection disconnects or changes identity
- **THEN** the companion clears or withholds the affected labels and does not treat unsupported or unavailable discovery as a complete empty result
