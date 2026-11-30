## ADDED Requirements

### Requirement: Writer keeps one preference per generation or refinement

Writer SHALL capture the effective preference when it accepts a new generation or refinement and supply it once as separate configuration context. Direct, preset and conversation routes SHALL follow the same request boundary. The exact request, source, draft and visible history SHALL retain their established meanings and permissions.

#### Scenario: Edit between a note and its refinement

- **WHEN** the user changes their saved preference after a note starts and before asking Writer to revise it
- **THEN** the original note finishes under its original preference and the new refinement uses the changed preference without restarting Buddy or rewriting the prior request

#### Scenario: Disabled before Writer accepts the request

- **WHEN** a verified disable or clear has completed before a new Writer request
- **THEN** the provider request contains no personalization part and preserves the prior source, task and export permissions
