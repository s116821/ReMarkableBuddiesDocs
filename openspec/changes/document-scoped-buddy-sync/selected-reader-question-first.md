# Show the first shared Reader question while the answer is pending

The existing installed display contract defines the heading and the order of the question and answer. This increment fixes when the new shared page becomes useful. Once Reader has stored the interpreted question, the user can see it during the answer request. It uses the existing page-first opening and applies to a newly created shared Reader page.

Keep the staged question, answer and saved-page evidence bound to the original exchange and destination. Use the existing guarded renderer and save observation. A write acknowledgement for the question and a verified saved answer are separate observations. The failure-reply path retains its separate specification and must preserve an already displayed question.

## Verification

- [ ] Model an installed first shared Reader hold. Hold the answer response and verify the exact question and heading on the already bound page before the answer model call, with no answer text yet.
- [ ] Release the answer and verify one heading, one question and one answer on the same page. Inspect the original exchange and its saved-answer evidence.
- [ ] Move away during question staging and verify that the original conversation retains the acknowledged question and source without typing on the other page.
- [ ] Change the page or its staged content before the answer write, and verify preservation and no replay. Check that source ink stays intact in each case.

Physical tablet behavior, existing conversation pages and typed follow-ups remain separate.
