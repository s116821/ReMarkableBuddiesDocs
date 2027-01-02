## 1. Preserve the next message

- [x] 1.1 Check for a queued Submit before retiring the current question listener.
- [x] 1.2 Restrict acceptance to the original live question and its newly published answer.
- [x] 1.3 Verify generated context, source continuity and stale refusal in the selected Reader regression, then synchronize the specification.

## Evidence

[Buddy #680](https://github.com/s116821/ReMarkableBuddies/pull/680) merged as [`f449651e`](https://github.com/s116821/ReMarkableBuddies/commit/f449651ecb2fdba9577ec935824e69bb9154936e). [The hosted check](https://github.com/s116821/ReMarkableBuddies/actions/runs/50752620170/job/156612914789) ran `installed_selected_native_submit_uses_the_saved_answer_and_original_capture`. The selected store kept the handwritten source and generated “8” for “double that again”, refused a stale claim and replay, and retained “16” under the next question. The answers were supplied by the test. Editor timing and hardware were outside this check.
