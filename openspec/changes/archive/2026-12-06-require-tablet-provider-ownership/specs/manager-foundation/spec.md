## ADDED Requirements

### Requirement: Buddy provider connections belong to the selected tablet

The tablet SHALL own persistent third-party credentials, provider requests, renewal, provider status and backup or synchronization checks. Both Manager editions MAY facilitate explicit browser consent for the selected, verified tablet through a supported operation. Manager SHALL obtain provider status only from that tablet and SHALL invalidate current status when that connection ends. Manager SHALL have no independent Buddy provider grant or direct provider polling and SHALL keep its existing fixed host transport and renderer trust boundaries.

#### Scenario: No current tablet

- **WHEN** the selected tablet is disconnected or unavailable
- **THEN** Manager SHALL prompt the user to reconnect and SHALL make no provider request or claim of current provider connection.

#### Scenario: Connected consent and status

- **WHEN** the connected tablet exposes a supported provider operation
- **THEN** Manager MAY facilitate consent and SHALL display the sanitized outcome reported by that tablet while the selection remains current.
