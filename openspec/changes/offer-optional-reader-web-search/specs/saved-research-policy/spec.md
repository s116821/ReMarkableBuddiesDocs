## RENAMED Requirements

- FROM: `### Requirement: Saved default-required research policy and immutable snapshot`
- TO: `### Requirement: Saved research policy and immutable snapshot`

## MODIFIED Requirements

### Requirement: Saved research policy and immutable snapshot

Configuration SHALL support only an optional required/disabled saved declaration. Absent or null SHALL resolve to Automatic for ordinary Reader and preserve the original declaration and serialization. A pure validated immutable typed snapshot SHALL supply the effective decision without altering prior request/history or explicit NoInternet priority. It SHALL NOT resolve environment or credentials, acquire research or imply runtime, source or native authority.

#### Scenario: Saved policy enters actual research composition

- **WHEN** a saved declaration is loaded and supplied to ordinary Reader
- **THEN** Automatic makes optional web search available only on supported final answer requests. Explicit Required attempts or refuses under its existing contract. Disabled and NoInternet make zero calls, with NoInternet taking precedence and retaining its distinct reason.

#### Scenario: Declaration defaults and later changes

- **WHEN** the declaration is missing/null, explicitly set/cleared, invalid, or changed after a snapshot
- **THEN** missing or null resolve to Automatic, invalid whole configuration refuses, and the prior snapshot remains unchanged without an implicit reload or runtime claim.
