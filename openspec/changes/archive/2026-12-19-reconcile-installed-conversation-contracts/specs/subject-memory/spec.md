## ADDED Requirements

### Requirement: Installed Reader scopes memory to verified original notebook evidence

When subject memory is enabled, ordinary installed Reader SHALL use the verified original capture's document ID and interpreted question for the answer-stage query. It SHALL include only eligible document and global facts under the existing profile, relevance and size limits. It SHALL keep memory out of handwriting recognition and retain the existing unscoped and selected query rules where applicable.

#### Scenario: Two notebooks have different facts about the same subject

- **WHEN** Reader interprets a source question in one verified notebook
- **THEN** the answer may receive that notebook's eligible facts and eligible global facts. Other notebooks' facts are excluded, and the original question and source evidence stay unchanged.

Source: [installed Reader document memory controls](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/workflow/resident_source/tests/installed_reader_memory.rs#L220-L233).
