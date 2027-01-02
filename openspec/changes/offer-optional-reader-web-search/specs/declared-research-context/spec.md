## RENAMED Requirements

- FROM: `### Requirement: Explicit default-required research decision`
- TO: `### Requirement: Explicit research decision`

## MODIFIED Requirements

### Requirement: Explicit research decision

Ordinary frozen source/memory composition SHALL support Automatic, Required and Disabled. Automatic is the default and SHALL record Offered with no separate Provider attempt, query or sources. Offered records tool eligibility only and SHALL NOT claim that a search ran or that evidence exists. Explicit NoInternet takes priority and SHALL remain distinct from configured Disabled. Required provider absence, error or unavailability SHALL refuse. Preserve exact prior request, history and context. This stage grants no installed policy, network, model, evidence publication or native authority.

#### Scenario: Automatic leaves the lookup to the answer model

- **WHEN** research context is composed under Automatic without an opt-out
- **THEN** its status is Offered with zero provider calls and no query or source records.

#### Scenario: Required research and explicit opt-out

- **WHEN** explicit Required is composed, a provider is absent or unavailable, or an explicit NoInternet or configured Disabled choice applies
- **THEN** Required makes at most one admitted Provider attempt or refuses honestly. NoInternet takes precedence and both disabled reasons remain distinct with zero calls and no fabricated evidence.

#### Scenario: Complete immutable input

- **WHEN** a synthetic Provider receives a valid research request or reenters mutable local data
- **THEN** it receives the entire exact frozen context with a bound context digest, conversation, request and time. No request or history truncation or summary replaces that input, and the retained prior context bytes remain unchanged.
