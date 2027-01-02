## 1. Implement the observation profile

- [x] 1.1 Distinguish the hardware and enforce profile and output boundaries.
- [x] 1.2 Validate and capture padded portrait frames with checked decoding.
- [x] 1.3 Validate and normalize first-generation touch input in the shared observer.

## 2. Verify and deliver

- [x] 2.1 Add profile, layout, gesture and refusal cases to the existing automated checks.
- [x] 2.2 Build the development examples for ARM and compare observation with the authorized project fixture. Record physical limits and unchanged source evidence.
- [x] 2.3 Review implementation against the scenarios, synchronize the canonical spec, validate and archive this change in the linked delivery.

## 3. Exercise Reader admission without activating output

- [x] 3.1 Add an explicit development-only preflight and cover command isolation, wait bounds, loss, refusal and stable source checks.
- [x] 3.2 Exercise saved-page capture and rendering and the timeout path on the authorized device. Distinguish results from physical hold and installed service acceptance.
- [x] 3.3 Qualify the imported ink layout with pinned geometry, rejection cases and a repeat of the real saved-source observation.

The [tested Buddy revision](https://github.com/s116821/ReMarkableBuddies/commit/74208a40a795ddb7b00058490b5b19c44410569a) rendered the saved circle on firmware 3.29.1.0. A two-second wait without a finger timed out without reporting a snapshot. These trials cover the development commands only. Physical gesture, live editor identity, panel completion and installed service acceptance remain separate.
