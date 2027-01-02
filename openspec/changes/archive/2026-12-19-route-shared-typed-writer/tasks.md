## 1. Shared editor

- [x] 1.1 Reuse the retained message and exact shared page selection for Writer without duplicating a user turn.
- [x] 1.2 Route the typed request with the original context, respect module settings and clarify a missing draft.
- [x] 1.3 Present the response on the same page and allow a later question, refinement or reviewed Save.

## 2. Verification

- [x] 2.1 Verify generation, revision, follow-up, source ownership and refusal paths through hosted checks.
- [x] 2.2 Review, sync and archive the completed software change. Record what still needs physical and provider checks.

[Buddy #601](https://github.com/s116821/ReMarkableBuddies/pull/601#issuecomment-7857720405) merged at [b400233e](https://github.com/s116821/ReMarkableBuddies/commit/b400233ea49d465e9668fdb3746ba3b1579c2c04). The [hosted scenario](https://github.com/s116821/ReMarkableBuddies/actions/runs/50422843029/job/155577284764) used scripted replies and modeled page observations. It kept one typed turn per request, the original image and the arithmetic exchange through drafting and revision. It checked the selected output and stale refusal, prepared the revised note for Save and recovered that revision for the next question. Hardware typing, live provider delivery and starting with Reader disabled were outside this check.
