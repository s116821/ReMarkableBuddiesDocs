# RM1 maintenance package source verification

- [Buddy #362](https://github.com/s116821/ReMarkableBuddies/pull/362) at `66dbaee18f0c75c761a526289b75648c5255cb90`.
  Forty-five offline packaging and receipt tests and four tests with the pinned
  APK tool passed. The independently checked single ARMv7 test-key package used
  synthetic executable bytes with a public client ID. The offline solver
  accepted RM1 3.29.1.0 and refused the wrong model, firmware, and architecture.
  The pinned APK tool also installed and removed the inert package with separate
  disposable database and payload roots. The Manager parser found its one
  recorded owner and exact executable path in the actual installed database.
  The pre-existing home directory kept mode 0700 through both operations.
- [Manager #125](https://github.com/s116821/ReMarkableBuddiesManager/pull/125) at `a43f603bdafae6800382783191c4c9aa1c1f93b8`,
  reconciled with parent `52430284333db5f0f8dbbe7e94a599c06c0c383b`.
  The wired Drive Begin fixture used a matching package record and the fixed
  executable. Wrong or ambiguous firmware, wrong package architecture,
  missing or contradictory ownership, and an unsafe file refused before
  dispatch. A package change during the command invalidated the response.
  The shared selector retained the standalone and resident routes.
  Ninety-six Windows-host tests passed, with 17 platform-specific skips.
- Review the implementations and this change together. Integrate both
  implementations and run the parent preview checks before merging the
  specification. Device installation, live Drive consent, registered release
  binaries and production trust qualification remain separate.
