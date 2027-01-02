## ADDED Requirements

### Requirement: Installed Writer honors the enabled modules

A qualified installed Reader/Writer profile SHALL accept Writer input with Reader disabled. A released three-contact blank start SHALL use the existing empty-conversation path with no model request. A released corner hold SHALL first consider a queued action for the current activation, operation, draft or selected target, document, page and expiry. Claiming an action SHALL require the release's original selection and a current page order. If no queued action owns the release, the shared input path SHALL classify the captured request. Writer SHALL remain unavailable when disabled or the installed profile does not support the action.

#### Scenario: Writer-only service receives a reading question

- **WHEN** the installed service recognizes a reading question with Writer enabled and Reader disabled
- **THEN** it retains the recognized request, explains how to enable Reader and makes no Reader answer or research request.

#### Scenario: A queued action changes before claim

- **WHEN** a corner release selected a queued refinement or supported regional generation and its request is replaced, expires, or its page or order changes
- **THEN** Buddy does not run that action or consume a replacement or other-page request on the old release.

#### Scenario: No queued action owns the release

- **WHEN** a valid corner release finds no eligible queued action for the current page
- **THEN** Buddy submits the captured source to shared intake without claiming another page's queued work.

Source: [stock Writer-only admission](https://github.com/s116821/ReMarkableBuddies/pull/481) and [resident Writer-only controls](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/workflow/resident_source.rs#L4894).
