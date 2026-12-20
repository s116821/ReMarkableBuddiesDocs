---
name: reader-buddy-testing
description: Verify installed Buddy Reader on an authorized development tablet, from the physical trigger through the live model to the answer visible on the next page. Use for attended product testing and authorized unattended observation.
---


This shared workflow is maintained only in Docs. Run Cargo, scripts and device
commands from the selected Rust checkout; resolve component paths there.

# Reader Buddy tablet testing

Use this checklist with Git, Cargo, SSH/SCP and a screenshot viewer.
Follow [development validation](../../../CONTRIBUTING.md#development-validation):
when an authorized development tablet is available, build the changed software
and run it on that tablet, exercise the actual workflow and relevant edge cases, inspect the
result, and fix/repeat as needed. Leave automated component/regression suites to
existing CI; host tests, ARM builds and emulation are not tablet acceptance.
Local simulation/emulation is for parallel work while another worker owns the
tablet, or contributors without authorized hardware. Record unperformed native
cases for maintainer acceptance; do not imply hardware was tested.

Coordinate with the person at the tablet for a finger gesture or a visual check.
Unattended device access requires an authorized idle development tablet and full
SSH access. During an attended test, use only the observation or changes agreed
with the person using that development tablet.

Reuse the verified build and keep the earlier failure evidence. Record the source
revision or diff and binary checksum for each hardware test batch.

## Device and service coordination

- Identify the device and firmware from live state. Authorization for a development
  tablet does not extend to a paired personal tablet. Announce device changes and
  honor the user's existing scope; this skill grants no new mutation permission.
  After an RM2 firmware update, use the SDK's [firmware qualification guide](https://github.com/s116821/ReMarkableOpenSDK/blob/main/docs/native/resident-components.md#qualify-the-next-firmware-update)
  to compare the new build with the last one tested and recheck the affected capabilities.
- Use the single installed Buddy service with its normal configuration and live
  provider. Verify the running build before the test. If the service cannot start,
  diagnose startup and repeat the affected flow once it runs. Exercise one-shot
  binaries, scripted input and model stubs off the tablet in the existing CI
  pipeline or simulator.
- Start each independent end-to-end run with clean Buddy test state. Retire the
  previous run, reset its disposable data through a supported app operation or
  select a fresh test profile, then restart Buddy normally. If the earlier run
  consumed the build's one activation per boot, coordinate a normal tablet reboot
  and verify readiness after startup. Keep the configured provider, credentials,
  and the user's notebooks. Use a disposable test copy. Before cueing a finger
  press, verify that the installed service is listening, the copy has the
  expected pages and ink for the case below, and it has no prior requests, page
  bindings or pending insertions that can affect this run. Resolve a failed
  setup check before involving the tester.
  Continuation, upgrade and recovery tests keep the specific history they exercise.
- Check free space on both the installation and notebook filesystems. Measure the
  notebook filesystem again after staging. The tablet can refuse to add a page
  while it still reports free space. Stage on a suitable writable partition, retain
  a verified rollback, set executable permissions, then replace atomically. Reload
  service definitions only if changed. Verify the installed binary checksum and
  actual restart behavior; a successful upload alone is not installation evidence.
- Check credentials by presence/permissions or a bounded authorized request, never
  by printing values. Keep keys out of arguments, logs, artifacts and commits.
  Distinguish task-authorized paid API tests from purchasing or redeeming account
  capacity/reset credits; a restriction on the latter does not prohibit the former.
  On missing credentials or a repeated unchanged connectivity failure, finish
  independent checks and report it; do not loop through credential retries.

## Exercise the reading workflow

Use a disposable, authorized test document. For PDF acceptance, use an actual
technical paper with a selected concept and a verifiable question. The circle
selects the topic; surrounding page content and model general knowledge are valid
supporting context. Do not impose a source-only restriction. Paper-specific values
must still match the paper rather than be invented or replaced from memory. Preserve its
original bytes and page order; compare hashes and inspect native annotations.

For [automatic answer-page creation](../../../openspec/specs/reader-answer-pages/spec.md#requirement-successor-navigation-and-identity-heuristic),
start with insertion in the middle of a two-page notebook.

1. Prepare a source page with saved handwriting and a question, followed by an
   ordinary non-conversation page with distinct saved ink. Open the source and
   record both original pages, their order and their ink.
2. Hold one finger in the configured corner (lower-right by default) for
   **two seconds**, then lift. The release triggers Buddy.
   Verify that Buddy captures the source and visibly selects the new adjacent
   Buddy page **before the first provider request**. Compare the page transition
   and the request-start event from the same run. Confirm the answer is visible
   on that same page.
3. Check the notebook order is `[source, new Buddy page, original neighbor]`
   and both original pages and their saved ink are intact. Return to the source
   and submit again. Verify that Buddy selects the same conversation page before
   the first provider request, keeps the first turn visible and leaves the
   notebook at three pages.

Test last-page append separately in a disposable one-page notebook with saved
handwriting. For example, use a circled `24 / 6` with “What is the answer to
this?” beside it. Use the same hold and verify `[source, new Buddy page]`,
intact source ink, selection before the first provider request and a visible
answer of **4** for that example.

Test the standalone archive with its prepared blank successor when that
distribution is in scope. [Installation modes](https://github.com/s116821/ReMarkableBuddies/blob/main/README.md#using-reader-on-the-tablet)

Ask a follow-up and confirm it appears in the same conversation with the first
turn intact. Check the visible question transcription and answer.
Use source-specific numbers, uncertainty and units to distinguish reading the
paper from supplying a remembered value. Verify actual rendered operators and
exponents; a correct API response does not prove correct keyboard output.

Include representative connected cursive and shorthand, varying slant and spacing,
plus ambiguous/illegible and absent-question cases. Preserve failures. An abstract
summary after misreading a question is a failure, even if every source fact is true.
Compare the displayed question with the original handwriting. The combined
preview can read the request once and use the next call to compose the answer.
For builds that independently reread the question, check that uncertain or
conflicting readings stop the answer. Record false rejections too.
Retain the failing handwriting when diagnosing a miss. Record whether Buddy saw
the actual gesture, received a provider response, saved the page, and displayed
the answer. If a finger press produced no request, record the failed trigger.

Check a short tap versus a held trigger and navigation back to the source.
Inspect UI state between dependent actions: selecting an eraser
and opening its menu can require separate taps. Confirm old ink is gone before
drawing another fixture. Keep printed content separate from editable test ink.

## Capture and evidence

The normalized screenshot is useful for navigation but can lose dense PDF digits.
Inspect native detail as well. Full-width overlapping strips preserve entire
question/text lines; left/right crops previously split a readable question.

Record the expected and observed result alongside the relevant sanitized log.
A direct observation or a single-page screenshot is sufficient for visibility.
Keep affected editable data when needed for recovery. Record failures and subsequent
repairs without relabeling old evidence as a pass on a newer build. Read the existing
CI results for the changed revision and verify the final installed build on hardware.
Do not equate an architecture build with hardware validation on that device.

For a PDF input, use the [reference document](https://github.com/s116821/ReMarkableBuddies/blob/main/docs/validation/README.md#reference-document).
Exercise it through the installed service and physical gesture described above.

The tablet operator owns cleanup for each completed or rolled-back run. After
verifying the retained package and evidence, remove that run's obsolete installer
copies, extracted staging files and temporary captures from the tablet. Keep the
active installation, its rollback, needed evidence and the user's documents.
Check the free space recovered on the notebook filesystem and name an owner and
review point for any staging files still needed. [Development hygiene](../development-hygiene/SKILL.md)

Before stopping, restore the agreed service state, leave the test document in a
known state, and stop test processes created for this work. Report
what passed, what failed or remains untested, the installed build, and the next
concrete step. Firmware changes, pairing/sync, extra providers and new features
remain outside a compatibility test unless separately authorized.

## Bounded service diagnostics

For local simulation use the separate [simulator testing skill](../reader-simulator-testing/SKILL.md).
For an already authorized native run, see [journal and RUST_LOG guidance](https://github.com/s116821/ReMarkableBuddies/blob/main/README.md#viewing-logs-with-journalctl).
Prefer a bounded relevant capture such as:

```sh
journalctl -u reader-buddy.service --since "10 minutes ago" -n 200 --no-pager -o short-precise
```

`-f` follows continuously; end that observer when the test finishes. `RUST_LOG`
controls application log emission; journal priority filtering is not guaranteed
to reflect env_logger's Rust levels. For extra detail, set the documented scoped
filter for the authorized test process or service, preserving the prior environment
and restoring agreed service state afterward. Do not dump the entire environment
or credential-bearing configuration. Inspect logs/debug images before publishing;
they may contain document text even when secrets are omitted.
