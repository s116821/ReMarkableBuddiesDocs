## ADDED Requirements

### Requirement: Native range effects and durable history settlement

Native exchange Undo/Redo SHALL consume an actual current platform-owned presentation/range capability, conditionally compare the entire before-state, verify operation-correlated completion/readback and preserve all non-owned content. Interrupted or uncertain native effects SHALL be durably reconciled without automatic replay, compensation, stale response resurrection or transfer of historical authority. Actual device ownership/latency and legacy newline/persistence compatibility SHALL be qualified before native completion is claimed. The delivered host controller and modeled fixture alone SHALL NOT satisfy this requirement.

#### Scenario: Current native owned exchange
- **WHEN** actual native input and exact page/session/visit/content/turn ownership authorize a conditional history action
- **THEN** only the eligible newest complete exchange may change after verified completion/readback, preserving composer/focus/header/status, older content, source records and external exports.

#### Scenario: The answer and next draft save together
- **WHEN** the original confirmed save includes a new draft above the newest complete exchange
- **THEN** Undo and Redo SHALL preserve that draft, its line breaks and the earlier exchanges. The draft SHALL remain available for Submit without being copied into the history journal or treated as transcript text.
- **AND** a later change to the saved page SHALL invalidate the original gesture permission.

#### Scenario: User edit or uncertain native completion
- **WHEN** the native owner changes, a protected/unrelated region is edited or completion/readback is lost or contradictory
- **THEN** eligibility is invalidated and durable reconciliation is required without broad deletion, automatic replay or fabricated success.

#### Scenario: A saved edit outlives the editor connection
- **WHEN** a conversation is reopened with an outstanding local history edit and the saved page matches its expected result, binding and unaffected content
- **THEN** Buddy records that save against the original operation, preserves any editor receipt and permits new submissions without repeating the edit.

#### Scenario: The original page is still on disk
- **WHEN** the original editor could still save the pending edit
- **THEN** the unchanged file alone cannot settle the operation. A replacement editor opening that exact original page with the same local binding may settle it as unchanged without resending the command.

#### Scenario: Restart or restored replacement history
- **WHEN** a process restarts or a newer/restored aggregate replaces the prior history
- **THEN** old native grants cannot be recreated from stored bindings or modeled receipts, and interrupted effects cannot resurrect stale content or duplicate an external side effect.

#### Scenario: Undo a Shared answer just saved on this tablet
- **WHEN** the current editor confirms a new handwritten or typed Reader exchange in a Shared document on this tablet and the same visit, selected answer and visible page still match
- **THEN** the usual Undo and Redo gestures SHALL remove and restore only that exchange, preserving the draft, earlier conversation and next Submit without changing synchronized history.
- **AND** installing a competing version before dispatch SHALL invalidate the grant even if the conversation root is unchanged.
- **AND** imported records, reopening the page, failure notices and independent draft saves SHALL NOT arm a history action.
