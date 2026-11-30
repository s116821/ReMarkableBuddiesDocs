## ADDED Requirements

### Requirement: Writer keeps one preference per generation or refinement

Writer SHALL capture the effective preference once when it accepts a generation or refinement. When that preference is enabled and nonempty, each model call that writes or revises prose SHALL receive it once as separate configuration context. Whole-notebook summaries and final synthesis SHALL use that snapshot. Handwriting recognition SHALL stay independent of the preference. Direct, preset and conversation routes SHALL follow the same request boundary. The exact request, source, draft and visible history SHALL retain their established meanings and permissions.

#### Scenario: Edit between a note and its refinement

- **WHEN** the running Buddy verifies and publishes a preference change after a note starts and before the user asks Writer to revise it
- **THEN** the original note finishes under its original preference and the new refinement uses the changed preference without restarting Buddy or rewriting the prior request

#### Scenario: Disabled before Writer accepts the request

- **WHEN** the running Buddy verifies and publishes a disable or clear before accepting a new Writer request
- **THEN** the provider request contains no personalization part and preserves the prior source, task and export permissions
