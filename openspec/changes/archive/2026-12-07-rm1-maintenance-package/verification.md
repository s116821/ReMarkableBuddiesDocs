# RM1 maintenance package source verification

- [Buddy #362](https://github.com/s116821/ReMarkableBuddies/pull/362) at `66dbaee18f0c75c761a526289b75648c5255cb90`.
  Integrated into the combined preview at [`3f13113c`](https://github.com/s116821/ReMarkableBuddies/commit/3f13113ced285657d3674da44616d741d1ee0124).
  Forty-five offline packaging and receipt tests and four tests with the pinned
  APK tool passed. The independently checked single ARMv7 test-key package used
  synthetic executable bytes with a public client ID. The offline solver
  accepted RM1 3.29.1.0 and refused the wrong model, firmware, and architecture.
  The pinned APK tool also installed and removed the inert package with separate
  disposable database and payload roots. The Manager parser found its one
  recorded owner and exact executable path in the actual installed database.
  The pre-existing home directory kept mode 0700 through both operations.
- [Manager #125](https://github.com/s116821/ReMarkableBuddiesManager/pull/125) at `0534b8c21828496ebe1a99886d4cd10ec9e03a64`,
  integrated into the connected backup preview at [`d556928f`](https://github.com/s116821/ReMarkableBuddiesManager/commit/d556928fc139da90b41c398764bf4a10b7da258e).
  The wired Drive Begin fixture used a matching package record and the fixed
  executable. Wrong or ambiguous firmware, wrong package architecture,
  missing or contradictory ownership, and an unsafe file refused before
  dispatch. A package change during the command invalidated the response.
  The shared selector retained the standalone and resident routes.
  The reconciled transport suites passed 96 Windows-host tests, with 17
  platform-specific skips. A final regression reproduced a false cable-loss
  result when first setup created `.config` and changed the home directory
  size and timestamp. Confirmation now accepts those directory changes while
  preserving ownership, permission, executable and connection checks. The
  affected suites passed 54 tests, with eight platform-specific skips.
- Both source changes are integrated into their previews. Device installation,
  live Drive consent, registered release binaries and production trust
  qualification remain separate.
