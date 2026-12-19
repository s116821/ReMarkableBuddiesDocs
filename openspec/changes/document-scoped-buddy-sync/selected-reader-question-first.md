# Show the first shared Reader question while the answer is pending

The existing installed display contract defines the heading and the order of the question and answer. This increment fixes when the new shared page becomes useful. Once Reader has stored the interpreted question, the user can see it during the answer request. It uses the existing page-first opening and applies to a newly created shared Reader page.

Keep the staged question, answer and saved-page evidence bound to the original exchange and destination. Use the existing guarded renderer and save observation. A write acknowledgement for the question and a verified saved answer are separate observations. The failure-reply path retains its separate specification and must preserve an already displayed question.

## Verification

- [x] Observe the exact heading, About line and question on the bound page at the modeled answer handoff, with no answer text yet.
- [x] Verify the answer-only tail and exact full-scene save on the same page, without typing the heading or question again.
- [x] Move away after the first-scene claim and before keyboard input. Reopen the Store and verify that the original exchange retains the interpreted question and generated answer, with zero keyboard writes.
- [x] Verify that a page change or an edit to the staged prefix prevents the terminal tail, and that a provider failure on the unchanged page appends only the fixed tail.

The two Linux all-feature fixtures passed in 372.89 and 68.35 seconds. The tested archive at `5d978d95` and the reviewed Buddy #429 head `71938b6c` share tree `69f6b0a00459bdc1a5b91d45c3cb8fd9d0a42c18`. The fixtures used a modeled resident peer, keyboard and provider. Physical text visibility and source-ink readback, live provider behavior, existing conversation pages and typed follow-ups remain separate. [Exact test evidence](https://github.com/s116821/ReMarkableBuddies/pull/429#issuecomment-7585550240)
