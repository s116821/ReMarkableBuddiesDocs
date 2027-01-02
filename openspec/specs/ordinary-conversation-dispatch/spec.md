# Ordinary conversation dispatch

## Purpose

Implemented ordinary-local dispatcher and bounded Reader/Writer/notebook receiving APIs. Typed input and completion/effect facts must be supplied by their verified owners; this contract does not claim native composer/page integration or enabled subject memory. See the [finite delivery](../../changes/archive/2026-11-06-unify-ordinary-conversation-dispatch/verification.md) and [unfinished integration](../../changes/unify-ordinary-conversation-dispatch/proposal.md).

## Requirements

### Requirement: Shared ordinary local dispatch
The ordinary local application SHALL route through a shared coordinator using the existing module settings and Ledger. The coordinator SHALL preserve exact request and eligible history, route only admitted intents, and retain one active operation. It SHALL exclude background nonlocal activation from this path.

#### Scenario: Switch receiving buddies
- **WHEN** a request is admitted to a different enabled buddy in the current conversation
- **THEN** the receiver gets the unchanged request and ordered Ledger history, with bounded verified associated media and separate preset and personalization content.

#### Scenario: Verified Writer visibility
- **WHEN** the page owner confirms the exact Writer response for its current draft, operation and visit
- **THEN** subsequent receivers see the exact response as a completed turn in the same exchange, while the original draft remains available for refinement and export.

#### Scenario: Shared historical image bytes
- **WHEN** multiple historical sources use identical verified PNG bytes
- **THEN** the receiving payload carries one attachment and retains each ordered source and ordinal association with its dimensions, attachment index and content digest.

#### Scenario: Bounded notebook receiving
- **WHEN** a fresh notebook generation or refinement is admitted against an existing ready local notebook Store
- **THEN** the existing stage runner processes the exact selected source and history, and the reducer receives digest-bound historical image attachments within the receiving budget.

#### Scenario: Refuse unresolved intent
- **WHEN** the module, page authority, required media or requested capability is unavailable, or export intent is ambiguous
- **THEN** dispatch refuses or requests clarification without a destination effect.

### Requirement: Guarded operation effects
The coordinator SHALL preserve release and invalidation semantics, reject duplicate and stale operations and revalidate ownership under the effect gate. Blank start SHALL call the admitted page owner with no model call.

#### Scenario: Cancel or replace before effect
- **WHEN** cancellation or a newer admitted revision invalidates an active request before effect dispatch
- **THEN** the old operation cannot render or export.

#### Scenario: Uncertain export settlement
- **WHEN** the existing destination owner cannot verify an attempted effect
- **THEN** reconciliation is required and the coordinator does not repeat dispatch.

### Requirement: Resident historical media remains available to receivers
Ordinary receiving SHALL resolve eligible ResidentCapture from the same frozen
context, verify original PNG and exact provider derivation through the existing
resident validator, and attach only its four provider derivatives. It SHALL
preserve source/ordinal/dimensions/attachment-index/digest associations through
deduplication. Existing attachment/count/association limits and one cumulative
resident-proof allowance SHALL be admitted before expensive reads/decodes.

#### Scenario: Resident history reaches another buddy
- **WHEN** an admitted Reader follow-up, Writer Generate/Refine or notebook reducer uses retained resident history
- **THEN** the exact verified overview/strips and ordered associations reach the existing receiver, the original remains provenance, and later handback retains actual prior text.

#### Scenario: Original or derivative cannot be proved
- **WHEN** a required original/derivative is missing, corrupt, recipe-inconsistent or exceeds the cumulative receiving allowance
- **THEN** receiving refuses before a model call without silently discarding the resident source or substituting current pixels.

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
