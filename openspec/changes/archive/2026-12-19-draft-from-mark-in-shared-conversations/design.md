## Context

The [shared editor](https://github.com/s116821/ReMarkableBuddies/blob/1b03f4bd2cff9f41c657bdaf00b3ac31e7f472ff/src/workflow/orchestrator/stock_reader/selected/typed/reply.rs) has already stored the typed message and claimed its place on the conversation page. An earlier turn owns the selected image.

## Decisions

- Pin the interpreted selection and original capture from the submitted message. Discard a stale request if another mark replaces that selection before publication. The routing response supplies intent only.
- Reuse the existing regional mask, handwriting recognition and draft generation. Keep the same operation lifetime, selected revision checks and memory and handwriting settings. A stale request or missing outline cannot authorize another image.
- Preserve the submitted user, the original capture and the question's page claim. Store the regional source with the draft preparation. Use the normal reply and refinement paths. Drafting never authorizes Save.

## Verification

Extend the hosted shared editor scenario to check the recognized image, retained source, single user message and stale request refusal. Preserve the [device acceptance work](https://github.com/s116821/ReMarkableBuddiesDocs/blob/166d61c53e121a76d5b80b48e6652ed3b34cbd67/openspec/changes/confirm-source-targets-and-write-selected-content/tasks.md) for a qualified shared profile.
