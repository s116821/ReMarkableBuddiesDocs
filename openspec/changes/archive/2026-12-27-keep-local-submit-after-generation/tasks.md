## Implementation and acceptance

- [x] Check the existing Local typed question listener after publishing the generated answer and before claiming page output.
- [x] Extend the existing typed reply simulator to check the queued Submit, suppressed page write and use of the prior generated answer as context.
- [x] Sync and validate the conversation-context specification in the paired Docs delivery.
- [x] Confirm the queued Submit scenario in the hosted Buddy checks.
- [ ] Observe the queued Submit and resulting reply on an installed RM2.

## Evidence

[Buddy #766](https://github.com/s116821/ReMarkableBuddies/pull/766) merged into the combined preview at [e09e0b42](https://github.com/s116821/ReMarkableBuddies/commit/e09e0b42d2755c31cb7b58e013489678afe7d8a9). The [hosted check](https://github.com/s116821/ReMarkableBuddies/actions/runs/52139125802/job/161223779920) ran `typed_reply_settles_only_from_its_submitted_page_after_departure`. The simulated editor submitted “double that” after the answer commit. The next request included “4” as context. The page showed “8” above the original question, and “4” remained stored without a display confirmation. The test supplied the answers and did not exercise the physical keyboard.
