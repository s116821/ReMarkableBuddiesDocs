# RM1 maintenance package source verification

- [Buddy #362](https://github.com/s116821/ReMarkableBuddies/pull/362) at `1922d71aa9839c1d799be81de13064ad3f9bf4c6`.
  Forty-five offline packaging and receipt tests and four tests with the pinned
  APK tool passed. The independently checked single ARMv7 test-key package used
  synthetic executable bytes with a public client ID. The offline solver
  accepted RM1 3.29.1.0 and refused the wrong model, firmware, and architecture.
- [Manager #125](https://github.com/s116821/ReMarkableBuddiesManager/pull/125) at `b5e8a65032b647f95e01c8219ae4146f2e1b7585`.
  The wired Drive Begin fixture used a matching package record and the fixed
  executable. Wrong or ambiguous firmware, wrong package architecture,
  missing or contradictory ownership, and an unsafe file refused before
  dispatch. The affected Windows transport suites passed.
- Review the implementations and this change together. Integrate both
  implementations and run the parent preview checks before merging the
  specification. Device installation, live Drive consent, registered release
  binaries and production trust qualification remain separate.
