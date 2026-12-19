## ADDED Requirements

### Requirement: Current resident Reader failures use a verified existing Buddy target

For a verified unmarked question with a definite provider failure, ordinary resident Reader SHALL retain the original typed failure and matching User turn. It MAY present the question and the static sanitized description once through the guarded output owner on an existing verified bound Buddy page. It SHALL preserve the original caller result and source ink.

#### Scenario: The bound failure can no longer be presented safely

- **WHEN** an existing target cannot be confirmed, the request is canceled, or the original source changes before the next effect boundary
- **THEN** Buddy retains the actual outcome for history and does not submit feedback to a different page or create a new page to show it. Uncertain output remains uncertain without replay. Marked-question feedback retains its own owner.

Source: [existing, original and unconfirmed target controls](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/workflow/resident_source/tests/installed_reader_memory.rs#L251-L257).
