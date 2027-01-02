## ADDED Requirements

### Requirement: RM2 Qt development preview

The installed Reader SHALL use the Qt editor plugin only for an explicitly
selected development package whose firmware, kernel, editor, companion,
plugin and native profile match the approved set. Only the supervised
editor SHALL receive these Qt startup options. Stock recovery SHALL start
without them.

#### Scenario: A question precedes another ordinary page

- **WHEN** no current or adjacent conversation resolves and Reader confirms an ordinary page immediately to the right of the original source
- **THEN** recheck the source, session and page order, insert one conversation page between the originals and verify it is selected before calling the model
- **AND** keep the original page identities, order and content intact

#### Scenario: A component belongs to another build

- **WHEN** any required component or the platform differs from the selected profile
- **THEN** refuse the session without replacing the stock editor or trying a different adapter

#### Scenario: The preview ends

- **WHEN** the installed supervisor exits after session handoff
- **THEN** use the independent recovery path to restore the stock editor and its matching companion
