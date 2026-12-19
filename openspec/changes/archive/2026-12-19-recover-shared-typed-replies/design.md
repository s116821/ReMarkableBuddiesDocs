## Context

The installed [shared editor](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/workflow/orchestrator/stock_reader/selected/typed/reply.rs) retains and displays the question before dispatch. On failure it can exit before recording an outcome or preparing the next edit.

## Decisions

- Use the existing provider failure classification and shared Reader failure transaction. Require an actual provider handoff and an unchanged, current question. An interruption, replacement or refusal before dispatch must never produce a spurious failure reply.
- Show only the existing canned text. Keep it out of model history and out of the set of editable Writer drafts. Never use a failure as an answer or export receipt.
- Verify the exact page and saved transcript before accepting another message. Keep the original capture and earlier conversation. A changed page or a lost save confirmation cannot grant editing authority.

## Verification

Exercise the installed shared conversation logic through the existing arithmetic scenario with a scripted provider and modeled saves. Physical editor behavior and a connected shared account remain separate checks.
