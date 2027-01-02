# Acceptance and delivery checklist

- [x] Route a typed revision of a Shared notebook draft through the saved archive. Cover the original input, a single exchange, a fresh result, a stale selection and separate Save.
- [x] Keep the exact notebook draft available for a fresh refinement after a failed revision. Cover a failed revision and a new request using the same draft and archive without exporting.
- [ ] On a Shared tablet, reopen the conversation and ask for a shorter version with Return. After a failed revision, submit a new instruction. Confirm the new draft appears above the earlier messages and nothing is exported.

- [x] Keep the input line after confirmed long-draft notices for handwritten and typed requests. Include regression cases for an unsent edit, the draft used for refinement, changed history and Save without a displayed draft.
- [ ] On a Shared tablet, ask for a shorter version after the history notice, then verify Return displays the new exchange above the notice without exporting anything.

- [x] Keep Shared input available after a saved failure for page, circled and whole-notebook drafts. Include coverage for a new Submit, preservation of an unsent edit on return, and rejection of stale results and Save against the notice.
- [ ] On a Shared tablet, return to the saved failure, finish the unsent message and press Return. Check that one new turn appears above the failure and earlier turns.

- [x] Show a bound failure reply when handwritten Writer cannot produce a draft. Cover Shared page and notebook failures, including an explicit save request.
- [ ] On hardware, confirm the failure reply appears below the heading on new and reused pages without obscuring input or earlier turns.

- [x] Connect explicit whole-notebook drafts to installed Shared Writer. Cover ordered original pages, excluded Buddy pages, one authored turn, retained source and complete draft after reopen. Refuse incomplete input and show a notice on a writable page.
- [x] Route explicit whole-notebook Save through the verified draft and existing destination journal. Cover an unavailable destination without losing the draft or sending a partial note.
- [ ] Verify mixed paper and previously bound pages on a Shared tablet. Keep external export qualification separate.

Historical increment checkboxes are reconciled against their existing exact public
receipts and paired API delivery in [implementation status](implementation-status.md).
They are not new current-head test, provider, native or full-feature acceptance.
Unchecked compound requirements remain open where their end-to-end portion is
unproven; they do not reopen the individually accepted APIs below.

- [x] Read REM-52 and prerequisite/domain/Manager issue chronology; inspect REM-36 source and central contracts and active REM-37 record types.
- [x] Inspect provider documentation and maintained sync prior art; distinguish candidate mechanism from live-provider proof.
- [x] Propose modes, conditional publication, source-document projection, local fencing, media/restore/status contracts before implementation.
- [x] Obtain independent review at ebf8c72 accepting generic fixed-ID metadata create-or-read and transport fixtures only.
- [x] Obtain independent review accepting the admission/settlement/projector/application-matrix contract at 7e06d9; no implementation or live qualification follows from this acceptance.
- [x] Obtain Main's exact0830a9af owner review5442770097 and refreshed673c mapping; SCRAPPY owns storage, Main owns domain/journal/backend paths. Schema2 acceptance remains coordinated separately.
- [x] Obtain Main's efb8fd73 review accepting the coordinated proposal for an isolated selected-store/projector fixture slice; add history/bitmap admission coverage and propose the precise token/commit/activation/journal interfaces for owner agreement.
- [x] Complete the bounded interface/ownership agreement (`0830a9af` / accepted `7e06d9`) and disconnected opaque real-Store projection fixture in `a78d0ca`, preserved byte-exact in the independently accepted historical API delivery `0a258056` (blob `d37474a2`). See [provenance](implementation-status.md#source-and-review-provenance); no domain activation/admission or native authority was implemented by that fixture.
- [x] Read Main's exact0830a9af owner agreement (2026-10-07T13:09:56Z): SCRAPPY's selected storage implementation is unblocked; Main retains domain journal/projector/admission ownership.
- [x] Complete and review the bounded selected snapshot/guarded commit/atomic activation and original replay/fault-recovery increment. Historical API source `c8fe23c`, the [lineage receipt6072364455](https://github.com/s116821/ReMarkableBuddies/pull/31#issuecomment-6072364455), and the paired `0a258056` / `2f69e048` delivery establish this storage completion; full domain/worker acceptance remains open.
- [x] Implement and verify the bounded generic fixed-ID adapter slice without enabling shared-mode publication: original review `ebf8c72` and the historical API delivery recorded in [implementation status](implementation-status.md#source-and-review-provenance). This is local HTTP/source acceptance, not actual-provider qualification.
- [ ] Qualify or reject the candidate provider primitive using an explicitly authorized disposable app-data namespace; preserve reproducible evidence without secrets.
- [x] Implement the accepted generic scope/selection and conditional transport seam in historical API source `c8fe23c`, preserving domain-opaque storage/bounds; [the individually scoped receipts](implementation-status.md#source-and-review-provenance) and paired API delivery establish this increment only.
- [ ] Implement mode/binding isolation, bootstrap/catalog registration, outbox replay and first-winner replacement without stale auto-rebase.
- [ ] Integrate domain-owned aggregate projection and in-flight operation fence without duplicating REM-37/24/26/53 schemas or granting native authority.
- [ ] Implement versioned OS/file status, explicit portable configuration/media policy and validated selected-backup maintenance contract for REM-42.
- [ ] Verify two-client same-base winner, sequential A-to-B transfer, different-document/global preservation, clock skew, stale offline attempts, lost acknowledgement and interrupted publication.
- [ ] Verify clean/replacement tablet bootstrap, deletion/tombstones, corrupt/unknown-schema/interrupted restore, native page lag, active operation invalidation and intentional/incomplete media.
- [ ] Verify join/leave/switch/local-only and isolated backups cannot publish emptiness, merge namespaces, delete other backups or reuse device secrets.
- [ ] Run relevant Rust checks/simulator coverage and central Docs checks; distinguish host/provider/native evidence and remaining gates.
- [ ] Publish exact linked Docs/Rust revisions, inspect CI/bot feedback, obtain final independent review and coordinate merge order.
- [ ] Sync final as-built canonical contracts and archive completed scope only; retain unperformed provider/native qualification as explicit unresolved work rather than checking it off.

- [x] Independently review the bounded guarded commit/atomic activation increment, including history/replay/ancestor/fault/stale/media/unrelated-scope controls: the [lineage receipt6072364455](https://github.com/s116821/ReMarkableBuddies/pull/31#issuecomment-6072364455), [host qualification](qualification.md), and historical API delivery retain their exact-source attribution. No actual domain handoff or provider qualification follows.
- [ ] Implement portable selected backup/restore/migration policy before enabling these maintenance paths for selected stores; current explicit refusal prevents silent metadata loss.
- [x] Implement and locally verify the [portable selected archive/inspection candidate](portable-selected-maintenance.md), preserving original transaction/history/retained/media and unrelated data without minting portable live tokens; retain explicit restore/migration refusal until activation policy is implemented.
- [x] Independently review portable archive/inspection at source `423 -> 2ed` / Docs `7d -> 540`: [review5495568634](https://github.com/s116821/ReMarkableBuddies/pull/31#pullrequestreview-5495568634). Exact paired publication/CI was subsequently reconciled by the bounded API delivery; broader restore remains separate.
- [x] Add and locally qualify read-only original-publication predecessor lookup for Main's historical selection-pin validation, without minting live tokens or changing current membership.
- [x] Independently review the bounded original predecessor lookup and its exact-source qualification, preserved in [receipt6072364455](https://github.com/s116821/ReMarkableBuddies/pull/31#issuecomment-6072364455) and historical API integration. This historical lookup grants no current token or native authority.

- [x] Implement the bounded selected snapshot/guarded commit/activation/replay candidate; checkpoint cca7ea9d passed hosted CI, with domain/native/provider integration still disabled.
- [x] Complete bounded retained-only publication and old-reader refusal review/qualification: [the accepted API provenance](implementation-status.md#source-and-review-provenance) and [unchanged-reader procedure/evidence](qualification.md#unchanged-older-reader) retain the original `7d1403c` format1 positive control / format2 refusal. This is historical generic storage proof, separate from format5 and actual domain settlement.
- [x] Qualify retained-only publication with actual abrupt child-process exit before/after activation, original receipt/media reopen, unrelated-scope preservation and competing activation using one captured token; these are host storage fixtures, not domain/native/provider qualification.
- [x] Publish a reproducible [host qualification procedure](qualification.md) using the unchanged older test binary, an ordinary-open positive control, selected-format refusal and current-reader reopen; retain the separate domain/native/provider limits.
- [x] Verify exact noncanonical object/reference preservation and snapshot reference order for Main's immutable ancestor lookup; domain projection must not recompute object identity from parsed JSON. This is storage evidence only; Main's domain fix/review remains separate.

- [x] Repair and independently review post-open complete selected snapshot lineage refusal, including missing/corrupt parent metadata and parent-only required record/media; preserve exact-source prior review evidence.
- [x] Locally reproduce the post-open lineage read failure on the prior source, repair it with existing history/closure validators, and pass four corruption/restoration cases plus the affected selected-storage suite; this is host evidence, not independent successor approval.

## October 12 evidence reconciliation

The accepted repair checkbox above refers only to Buddy423cb0b / Docsc9f3ce7
and [independent five-case Windows receipt](https://github.com/s116821/ReMarkableBuddies/pull/31#issuecomment-6072364455).
It does not close generic modes/worker/provider/domain/native/maintenance or
whole REM52 acceptance. Earlier predecessor/archive acceptance retains its
original scope. No new Rust, provider/device operation or test matrix follows
from this Docs-only correction.

Main owns REM24 local memory domain/provider/context on its existing REM37
parents. The current generic contract is Namespace::SubjectMemory/schema1 with
record UUID identity, parent CAS and tombstones. The proposed portable memory
identity is profile UUID + Global|Document(stable UUID) + independent fact UUID
with a domain-frozen canonical UUIDv5 recipe. Main's local-only adapter refuses
selected stores; shared aggregate/catalog key, exact selected reference closure
and domain restoration/admission remain explicitly unimplemented. Per-record
CAS does not automatically establish a remote fact slot when membership shares
a document aggregate. Preserve unrelated document/global scopes and retained
evidence; do not create a second sync engine or change generic Store semantics
as a shortcut. Source: current domain-owner handoff and accepted storage/design;
this paragraph records coordination, not a new implemented wire schema.

## Archived selection domain-validation seam

- [x] Implement token-free historical selected-backup inspection with exact head/reference order and included media handles; reuse full archive validation and retain restore/migration refusal.
- [x] Verify real Store export/inspection, mixed namespaces, noncanonical references, retained media, absent/invalid scope, bounds, corruption of another scope and unchanged source/destination state.
- [x] Publish exact linked archive successor and obtain bounded independent review at2ed/540; no domain restore/provider/native qualification.

## Cumulative selected receiving read budget

- [x] Implement caller-owned budgeted selected snapshots with pre-I/O charging across heads/history/record verification/parsing/media and sticky exhaustion; retain full lineage and existing API semantics.
- [x] Verify real Store cumulative multi-scope exhaustion, historical/media/metadata limits before I/O, exact-bound positives, absence and unchanged tokens/source state.
- [x] Publish exact budget successor311/c93 and coordinate Main receiving caps with bounded independent review; no metadata-only or live-provider claim.

## Historical selected-envelope custody

- [x] Return already parsed historical selected envelopes in original reference order within the budgeted accepted lineage, without additional validation I/O or live tokens.
- [x] Verify actual Store re-rooted identity with and without retained old chains, facts introduced after Initialize, exact noncanonical reference order, unchanged budget usage and current-view separation.
- [x] Obtain bounded independent custody review of immutable488/943 content and Source488 CI; preserve prior accepted revisions.
- [x] Reconcile historical DocsPR7 pointer and final successor CI in the bounded delivery: final Docs320122c -> actual main2f69e048, with source31/main0a258056 and actual-main checks recorded below; no broader sync gate is waived.

## Durable selected outbox preparation

- [x] Implement original-operation journal/replay, explicit local withdrawal and current-token/binding/object validation using existing Store/file/slot primitives.
- [x] Verify real Store restart/fault/replay/stale/binding/generation/media and unrelated-scope controls without network/native effects.
- [x] Publish and independently accept bounded outbox preparation via [staging-repair review5496789194](https://github.com/s116821/ReMarkableBuddies/pull/31#pullrequestreview-5496789194), preserved in historical source `c8fe23c` and the paired API delivery. Mode/bootstrap/adjudication/worker/provider/domain/restore and full lifecycle retain their own gates.

## Accepted immutable increments

Independent archive read acceptance is review5495568634 at423->2ed/7d->540;
budget/lineage is5495556299 at2ed->311/540->c93; custody is5495938187 at311->488/c93->943.
These close their bounded independent-review portions only. At that historical
checkpoint DocsPR7 still advertisedc93 despite the correct owned943 branch. Its
linked-pointer/CI reconciliation was subsequently completed by the paired API
delivery recorded below; the full end-to-end parent lifecycle remains open.

## Outbox staging-residue recovery repair

- [x] Reproduce7e4 interruption residue before new intent and beside committed pending/withdrawn journal; reuse exact safe owned staging cleanup.
- [x] Verify preparation/withdrawal residue recovery, replay/current-token/descriptor/media preservation and unsupported foreign-entry refusal; deterministic residues are not actual process-kill evidence.
- [x] Publish and independently recheck the outbox staging-residue repair in [review5496789194](https://github.com/s116821/ReMarkableBuddies/pull/31#pullrequestreview-5496789194); the original failed residue reproducer and historical API delivery remain the evidence. This closes the repair only.

## Explicit mode/binding control

- [x] Implement private mode actor/device/backup identities, current tokens, original-operation replay and mode leases with legacy worker exclusion.
- [x] Bind selected outbox to shared mode epoch and verify transition/restart/replay/lease/binding/leave-rejoin/refusal/unrelated data preservation through real Store fixtures.
- [x] Publish and independently accept the bounded mode API and repaired history through [review5496889027](https://github.com/s116821/ReMarkableBuddies/pull/31#pullrequestreview-5496889027), historical source `a40503e` / `c8fe23c` and the paired API delivery. Actual worker/bootstrap/provider/domain/native qualification is separate.

## Read-only prepared-slot observation

- [x] Reuse exact provider metadata/descriptor validators for prepared GET-only observation and post-create observation.
- [x] Verify same/different pointer, account/app mismatch, absent/invalid/corrupt slot and no create/allocate/update/delete through host HTTP fixtures.
- [x] Publish and independently accept prepared-slot read-only observation in [review5496892636](https://github.com/s116821/ReMarkableBuddies/pull/31#pullrequestreview-5496892636), preserved by the paired API delivery. Live provider/bootstrap/domain/native authority remains unqualified.

## Persisted mode identity repair

- [x] Reproduce persisted reused backup identity and same-binding identity discontinuity through actual Store reopening.
- [x] Enforce load-time continuity and first-use identity; verify snapshot/lease/replay refusal, valid restart/replay and root-only replacement outbox control.
- [x] Publish and independently accept persisted mode identity repair in [review5496889027](https://github.com/s116821/ReMarkableBuddies/pull/31#pullrequestreview-5496889027), preserved by the paired API delivery. This closes identity continuity only, not whole mode/worker acceptance.

## Read-only outbox inventory
- [x] Identify missing recovery enumeration and document bounded custody-only contract before code.
- [x] Implement existing strict inventory reuse without journal mutation or current permission.
- [x] Verify restart/multiple scopes/stale/withdrawn/mode departure and corrupt/foreign whole-read refusal with exact-byte preservation.
- [x] Publish paired source/Docs, inspect hosted checks and obtain bounded independent review; preserve broader unfinished gates.

## Accepted outbox inventory receipt

Buddy8fc5d6cc/Docsdfdf4317 accepted only additive inventory in independent reviews [5511621272](https://github.com/s116821/ReMarkableBuddies/pull/31#pullrequestreview-5511621272) and [5511622231](https://github.com/s116821/ReMarkableBuddiesDocs/pull/7#pullrequestreview-5511622231), fully read. Exact aggregate hosted source38488792072 and Docs38488778757 completed SUCCESS. Reviewer inspected source/logs without execution. Hosted Rust1.99.0 full tests/formatting/strictClippy/ARMv7+AArch64 compilation differ from owner localRust1.98.1 ten affected tests. HostedDocs21strictitems/12Windows tests/19guidance+126preserved differ from local16/18counts. No transfer to liveDrive/native/worker/domain/restore/status or wholeparent lifecycle; existing change stays active.

## Disposable provider qualification resource contract
- [x] Prepare concrete account/application/operator/namespace/budget/evidence/cleanup decisions and primary API basis without live resources.
- [x] Independently review and verify the Version 2 two-owner harness at Buddy `11907e7e0023dcb74d7aea91ef22ebd0468a88eb`, including protected acquisition pins, serial Browser/Electron ownership, distinct Tablet contention, all visibility rows, original IDs/one-shot limits and exact cleanup. [Hosted Checks](https://github.com/s116821/ReMarkableBuddies/actions/runs/43811661557/job/133114500836) passed all ten example tests, including the Unix private-directory lease, protected grant path, frozen-ledger reopen and synthetic record replacement/reopen fixtures; six Windows tests passed locally. Version 1 inputs retain their original pinned executable. This source and fixture checkpoint does not qualify actual OAuth rotation, installed restart durability or provider execution.
- [ ] Confirm the authorized test tablets, disposable account and run limits for the [tablet provider check](provider-qualification-contract.md).
- [ ] Exercise provider contention and cross-tablet visibility using tablet-owned grants. Record actual backup, restore and cleanup results.

## October 19 bounded delivery reconciliation

This parent change remains **active and unfinished**. The ten implemented API
requirements were synchronized verbatim into the canonical specification. The
nine end-to-end requirements remain in the active delta; no archive is manufactured
and no worker/provider/domain/status/restore or native task is waived. Historical
unchecked mixed-scope tasks above remain open wherever their broader integration
is unfinished. The exact accepted slices and pending candidate gates are recorded
in [bounded delivery status](implementation-status.md).

- [x] Reconcile existing source, repair, mode and fixture reviews without rerunning unchanged qualification.
- [x] Prepare actual-main integration preserving Conversation/schema2 and ExportAssociation/schema2 in both runtime validation and the offline contract.
- [x] Synchronize only the ten implemented and previously accepted API requirements; retain all nine unfinished end-to-end requirements as active.
- [x] Complete changed-candidate compatibility checks and exact-head hosted checks.
- [x] Obtain independent review of only the schema/contract resolution, main preservation and bounded lifecycle delta.
- [x] Coordinate the bounded API paired squash delivery and actual-main CI/publication: Buddy31 ->0a258056 / Docs7 ->2f69e048; source39359373842 and Docs39359368436 passed. This closes that historical delivery only; the end-to-end parent remains unfinished.
- [ ] Finish the remaining end-to-end requirements before final parent sync/archive.


## Bounded portable preference artifact

The separately owned finite [export-portable-configuration](../archive/2026-11-06-export-portable-configuration/proposal.md) exposes explicit private product/personalization/research preference export and offline inspection. It does not settle this parent's portable record-key policy, archive inclusion, import/application, model/memory preferences or actual synchronization. Parent tasks remain open.


## Selected publication/recovery and product winner adoption

- [x] Establish exact current source/spec bases, retained branch/worktree ownership and existing provider-binding contract; preserve other lanes.
- [x] Propose the connected worker/public producer/adoption footprint and concrete legacy-worker/local-genesis/notebook-format conflicts before code.
- [x] Obtain independent maintainer precode and domain-owner review of the r2 retention, portable/local genesis and selected notebook compatibility contract; accepted before implementation. Remaining domain coverage and implementation checks stay open below.
- [x] Route the existing Worker by actual mode/qualification before credentials and connect selected Writer/memory edits with Store wake in reviewed source `24c1bb6`; [the connected-core receipt](implementation-status.md#connected-core-source-increment) preserves actual two-Store/local HTTP evidence. Production qualification remains closed.
- [x] Implement agreed immutable root/catalog/base/slot and durable original staging/attempt recovery through existing transport/file/outbox primitives.
- [x] Enforce mode/current binding and actual domain-gated handoff; never hold Store mutex during network or rebase a stale losing candidate.
- [x] Validate supported memory, conversation, notebook and portable-preference winners and apply one atomic winner-plus-local-unresolved closure. Recover activation-before-withdraw from the original receipt.
- [x] Implement and verify the bounded receiving-local memory genesis/catalog bridge in reviewed source `24c1bb6`, including original activation-before-checkpoint recovery and exact fact bytes; [the existing receipt](implementation-status.md#connected-core-source-increment) retains its attribution. Optional-domain and full parent coverage remain separate.
- [x] Implement the reviewed selected notebook generation stage, exact Source3/NotebookPlan/NotebookStage validation and actual selected notebook producer within this same feature; preserve ordinary format4 routes and old-reader refusal.
- [x] Implement the [handwriting and portable preference adapters](#accepted-portable-preference-and-confirmed-handwriting-integration) with distinct namespaces and typed owners.
- [x] Publish bounded truthful mode/committed/applied/pending/media status from actual original receipts and explicit failure states.
- [ ] Exercise the REAL producer/Worker/adopter with two Stores and actual HTTP adapter fixtures: same-base winner, independent scopes, catalog races, lost ack/restart/stale mode, active operation/settlement, notebook stages/media and abrupt activation recovery.
- [ ] Extend relevant maintained simulator scenarios; keep local protocol, actual-provider and native evidence distinct.
- [ ] Independently qualify the selected disposable provider/account/application/client binding under provider-qualification-contract.md before production publication; no live resource operation follows from source tests.
- [ ] Obtain exact final source/spec review and applicable checks, reconcile domain shared-file ownership and paired delivery, sync only as-built requirements and archive only completed named scope in the SAME implementation pair; do not merge precode alone or archive unfinished parent requirements.


## Shared-worker successor r2 concrete corrections

- [x] Reconcile protocol review db02c677 and independent domain review 2e03d6af into a preserved successor design; no Rust implementation claimed.
- [x] Add agreed-binding GET-only observation reusing exact pointer/descriptor checks, typed absence/invalid, and candidate comparison only for an actual prepared candidate; source4063d49, 11 fixed-slot HTTP tests passed.
- [x] Implement explicit CreateGroup control on existing mode dispatch/checkpoint: current ordinary admission for allocation only, persisted IDs/body, release/revalidate original token, exact conditional shared choice and current shared lease before create. Source `8c97cc2` verifies the bounded control with real local HTTP and CLI checks; production qualification remains closed and catalog registration/new-scope admission remain unfinished.
- [x] Recover never-submitted and uncertain original attempts by current admitted SAME-ID/bytes retry; stale selected attempts observe only, changed namespace admits no old network work.
- [x] Persist original passive receiving custody and reconcile exact Initialize/Activate receipts before checkpoint/health or outbound retirement in reviewed source `24c1bb6`; [existing local HTTP / restart evidence](implementation-status.md#connected-core-source-increment) does not imply full provider/domain qualification. Later catalog staging-boundary corrections retain their own evidence below.
- [x] Gate supported mixed conversation/memory, Reader, Writer and notebook paths on exact local registration and genesis. Publish receiving registration under the ordered catalog/scope gates and resume from the original activation receipt. Remaining optional domain gates stay with their adapter tasks.
- [x] Validate active winner and exact retained manifests separately; derive local uncertainty only from verified local Commit/predecessor lineage, preserve foreign history without effect authority, and block ambiguous lineage.
- [x] Keep own or competing winners containing an exact unresolved local receipt committed-not-applied; test exclusive-retention settlement separately without promising active-intent release.
- [x] Apply notebook semantic closure checks at live selected writer/adopter and recovery, fence actual model handoff/result commit, and recover stale capabilities only through exact original preparation under existing-only custody.
- [x] Run real Worker/Engine/two-Store branches for pull-only join/update, absent/invalid slots, first-root allocation/mode/root interruption and reopen, before-create restart, stale edit after preparation, passive activation-before-checkpoint, readiness windows, sibling retained/foreign receipts and overlap settlement. These are host fixtures; interruption/reopen evidence is not process-kill or live-provider evidence.

The bounded CreateGroup-to-first-fact regression is published in Buddy [`2be79fa`](https://github.com/s116821/ReMarkableBuddies/commit/2be79fa670cb22ebf94bf84499ec57db86dff030). It composes original control interruption/reopen, dynamic root/catalog creation, an actual selected-memory edit, Worker publication and passive adoption by a distinct Store without preseeded provider slots. Independent source review and [full hosted CI](https://github.com/s116821/ReMarkableBuddies/actions/runs/43570302977) passed, including this named regression, strict compilation/lint, application build and integration. Both original Workers stop and join before the next phase or final assertions, and the receiving query contains the exact fact/revision. This finite composition case supplements the accepted standalone control, Worker and domain tests; it establishes no live-provider or tablet behavior.

The final two offline recovery groups pass at reviewed Buddy [`520d89e`](https://github.com/s116821/ReMarkableBuddies/commit/520d89e5b47d2646f6bd87fd87a989778f1db9d1): three passive-slot routing cases and one mixed receiving-registration readiness case. The original [completed Checks log](https://github.com/s116821/ReMarkableBuddies/actions/runs/43577083163/job/132393590149) confirms all four named cases, with 1,278 library tests passed, none failed and 45 ignored. They use actual producer/Engine/Store paths and original receipts; the readiness case uses existing storage interruptions without a new production hook. Together with the earlier accepted branches, these complete the named offline recovery coverage above. The same revision's [full hosted CI](https://github.com/s116821/ReMarkableBuddies/actions/runs/43577083163) also passes Build and Integration; live provider, installed/native and full-parent acceptance remain separate.

- [ ] At later separately scoped provider selection, prefer suitable existing explicitly authorized OAuth/account with isolated disposable app-data resources and exact cleanup; reconcile the proposed contract before any execution.
- [x] Obtain successor acceptance before implementation; r2 accepted before source work. Final implementation/checks/spec sync/completed-scope archive remain required in the same paired delivery, not a planning-only PR.


## Initial reviewed-contract implementation progress

- [x] Enforce exact receiver-local catalog/genesis readiness across mixed current admission, selected Writer prepare/finish and selected Reader write; absent/corrupt receiving checkpoint grants no readiness.
- [x] Extend the actual mixed product regression with unregistered/checkpoint-corrupt refusal and exact-registration success; source61ed900 passed111 selected regressions with1 existing ignored test. These results do not cover the unimplemented connected worker or notebook stage.
- [x] Reconcile the provider resource proposal to permit a suitable existing explicitly authorized account/application with isolated disposable resources and exact cleanup, without authorizing execution.
- [ ] Complete the connected worker, original controls/receiving, domain retention/uncertainty, notebook format5/producer and their meaningful checks before final lifecycle/delivery.


## Accepted portable preference and confirmed handwriting integration

- [x] Record the reviewed portable/handwriting domain contracts in the active central change before real core/consumer integration; preserve delivered ordinary/import/Manager behavior.
- [x] Adopt the independently reviewed portable Artifact/LocalConfigSnapshot adapter through integrated parent458a4cd; this is not the completed selected producer/adopter/consumer route.
- [x] Add format5 portable namespace/typed owner, strict original-byte closure validation, explicit Inspect/Edit/Status selector, original receipt/no-op behavior and real Worker/second-Store adoption; bounded command/correction and real producer transfer are recorded at `b90b2a5` / `143eb62` / `23f7a70`. Production qualification and actual consumer/Manager gates stay open.
- [x] Capture admitted raw+typed local configuration together and integrate the selected Writer effective overlay, selected or established-absence pin, role/prompt gates and ordered handoff/result checks; preserve original recovery and excluded local values. Source `c249fa9` / Docs `a1af6c47` received independent review, publication and full exact-revision hosted CI; see implementation status.
- [x] Complete composed Source3 notebook consumer qualification in host fixtures, using the effective Writer role/prompt and joined selected memory at handoff and result publication. The independently reviewed publication-custody correction `893c6912` is included in `958cacf2`, whose [full hosted CI](https://github.com/s116821/ReMarkableBuddies/actions/runs/43544477417) passed. Installed/native and live provider qualification remain open.
- [x] Integrate the disjoint Handwriting1 raw-byte validator/projection/typed preparation adapter through reviewed parent82e11f2; keep ordinary leases and null-original refusal unchanged. Actual selected command/consumer integration remains open below.
- [x] Route handwriting through the existing format5 Store-atomic local operation check with bounded accepted transaction evidence. Exercise historical replay, concurrent competing correction scopes, and separation of imported envelopes from local receipts at `fd92de7`.
- [x] Connect the confirmed command, correction catalog/genesis, exact sample/tombstone/rollback, fixed-slot winner and passive receipt. Exercise retained alternatives, omitted or missing samples and two real format5 Stores at `fd92de7`.
- [x] Verify cross-profile and cross-producer operation custody through the real selected preference and handwriting commands, including both operation orders, format5 and promoted format6 compound-base stores, original Status and reopen. The `192365b3` regression and inherited Store guards pass in the combined Buddy `520d89e` [hosted Checks](https://github.com/s116821/ReMarkableBuddies/actions/runs/43577083163/job/132393590149); this is host-fixture evidence, not provider qualification.
- [x] Route profile-wide Query through the verified selected catalog and exercise completeness, omission and response bounds across multiple correction scopes at `256e2d6`.
- [x] Compose frozen Buddy105 `cba080c1` recognition interfaces with the actual selected Reader and Writer image receivers. The existing combined source and its guarded receiving fixtures pass in Buddy `520d89e` hosted Checks. Preserve Buddy105's separate model-fidelity and live qualification gates; selected data transfer alone is not recognition evidence.
- [x] Complete the automatic selected Reader recognition path through actual submission and result publication, including metadata-first ranking, target exclusion and stale context refusal in the real Store fixture.
- [x] Connect the typed selected Writer image receiver to the existing guarded normalizer and selected Writer preparation. Preserve exact source/turn/media custody, separate single-use model stages, one deadline and read allowance, and original-only recovery.
- [x] Exercise the actual selected Writer image receiver with a real Store and scripted owned engine. Prove exact examples and target exclusion, complete-empty and partial-empty behavior, stale source/preference/correction refusal at submission and publication, and no duplicate normalization after historical or unacknowledged preparation.
- [x] Exercise exact examples, target exclusion, metadata-first capped ranking, stale handoff/result fencing and incomplete versus complete-empty behavior through the actual selected Reader and Writer image receivers. Buddy `520d89e` hosted Checks pass the existing real-Store/scripted-engine cases, including promoted Reader target publication and Writer original-only preparation recovery. Live model fidelity, circled-target ingress and tablet qualification remain open.
- [ ] Connect explicit confirmation of a correction in the installed conversation to the existing handwriting command. Verify that an ordinary follow-up alone creates no learning record.
- [ ] Verify the confirmed example on a second tablet through Shared sync. An isolated backup restore exercises a different path.

Track [Manager integration](#shared-preference-manager-and-backend-command-integration), promotion of ordinary records, broader schemas, isolated backup, model accuracy and live provider and device checks separately. Completing the adapters does not close those tasks.

## Shared-preference Manager and backend command integration

- [ ] Integrate the Manager-owned [accepted detailed contract](shared-preferences-manager.md), guarded panel/controller and common browser/Electron host paths in the same coordinated Buddy/Docs/Manager delivery; preserve existing saved-file import/export.
- [x] Implement the [versioned Inspect, Edit and Status command](#shared-preference-one-shot-command-increment) with bounded, duplicate-free input and output, explicit private text disclosure, effective field origins and a guard tied to the original local configuration.
- [x] Resolve Status against the original operation, guard, patch digest and stored receipt. Keep uncertain outcomes unresolved without retaining the private patch, replaying Edit, rebasing or creating another operation index.
- [ ] Exercise identical real guarded browser/Electron paths against the actual Buddy command for unsupported older Buddy, local/shared routing, established absence, selected readiness, sparse/null edits, no-change, stale pins, busy resident Store, post-dispatch unknown and original Status.
- [ ] Verify opaque-reference expiry/replacement/navigation/mode/connection/boot/deadline/cancellation behavior and bounded private frames, preserving unresolved originals and requiring fresh inspection plus deliberate confirmation after conflict; no automatic service Stop, saved-file fallback or provider access.
- [ ] Keep Edit unavailable until successful authoritative selected Inspect and exact backend correspondence; distinguish local pending/upstream applied/replaced state, effective inspection snapshot and unverified running activation.

The backend's actual busy-Store refusal case is accepted in Buddy [`fa5a3e1`](https://github.com/s116821/ReMarkableBuddies/commit/fa5a3e1718728200be2684a32b0faeddf84d926d). [Full hosted CI](https://github.com/s116821/ReMarkableBuddies/actions/runs/43574070148) passed, including `active_store_lock_refuses_shared_preference_cli_without_mutation` and all four shared-preference CLI cases. With the original Store held open, actual Inspect/Edit/Status children return bounded private-free busy reports with original correspondence and leave the complete fixture membership/file hashes unchanged. This does not complete browser/Electron parity or positive Inspect/Edit through a real qualified provider binding; those requirements remain open above.

## Connected core verified increment

- [x] Publish reviewed source24c1bb6 in the existing implementation draft: reuse the existing Worker loop, original attempt/receive custody, selected commit wake, domain byte validation and receiving-local registration; keep production qualification closed.
- [x] Exercise actual selected memory mutation and selected Writer model-entry/finish through the real local HTTP adapter and second Store, including first join/update, batch_items=1, Worker restart, lost create acknowledgement and activation-before-checkpoint original recovery; use a deterministic local engine and an already-created modeled root/catalog.
- [x] Preserve the exact-bound download failure, implement the bounded EOF probe without accepting oversized data, and verify exact/oversized/zero-bound behavior; pass163 storage regressions, strict all-target/all-feature Clippy and formatter checks with tested files unchanged by commit.
- [ ] Complete actual CreateGroup/catalog registration, broader uncertainty/retention, selected Source3/format5 producer, optional-domain consumers/CLI and applicable live/hosted qualification before final parent delivery; the connected fixture increment does not close those gates.

## Compound storage verified increment

- [x] Preserve the ordinary ready/incomplete notebook guarantee and correct the deterministic duplicated-preflight-descriptor busy race; keep actual Store reacquisition and new-owner exclusion assertions.
- [x] Implement original actor/source/target/operation/group/binding/mode-bound existing-only format5 staging, static contract/feature hashes, verified byte copying, one CURRENT switch and exact original capability reconciliation; refuse live selected-source re-rooting and missing published markers.
- [x] Verify controlled preparation interruptions and four actual subprocess deaths, real ordinary notebook Source3/plan/stage/media preservation, foreign-actor closure/local metadata and format5 Worker recovery; enforce Store-atomic operation reuse across real selected memory producers with exact replay.
- [x] Execute the separate trusted older-host-executable read-only compatibility gate, retain its format4 positive control and unchanged format5 metadata refusal, and pass175 storage plus17 Reader CLI cases, strict Clippy and formatting; keep default ignored witnesses and actual invocation evidence distinct.
- [ ] Complete the actual selected Source3 notebook producer/runner, group/catalog/new-scope controls and remaining domain/CLI/consumer/qualification obligations before syncing or archiving the unfinished parent.

## Additive catalog verified increment

- [x] Discover explicitly registered local memory/document scopes from exact current domain registration/genesis, retain original allocation/proposal in the existing checkpoint, and extend only the verified accepted catalog set under current mode and ordered gates; source `e1c170f`, independent review/hosted publication pending.
- [x] Preserve actual document-only ownership, losing explicit fact custody through reopen and original staging/outbox recovery; reproduce the preparation-write window and persist conservative intent before that write, with actual durable-write fault/reopen controls for present versus missing journals.
- [x] Verify all 8 catalog HTTP cases within 191 storage tests / 2 existing ignored gates, plus 74 conversation tests, strict Clippy, formatting and unchanged committed input hashes; keep the earlier pre-intent correction run and initial failures separate.
- [x] Reconcile thirteen obsolete historical increment tasks and three already reviewed connected-core implementation tasks against existing exact-source public receipts and paired delivery, without reopening qualification or closing broad parent work.
- [ ] Verify first use of a new scope with a live provider, including notebook selection and recovery after an uncertain result. Keep device and release checks open.

## Portable record verified increment

- [x] Add format5-only portable namespace/contract and legacy-family publication refusal, exact raw V1 record/chain projection, group-stable key/UUID and original-condition-bound pure preparation; source `8a50104`, accepted with the independently reviewed `76095e7` correction and published in the existing implementation draft.
- [x] Verify declaration-based no-op versus null/empty/omitted fallback, duplicate raw JSON, foreign/conflicted history, real selected Store reopen and all four legacy-family refusal controls; pass 25 portable configuration and 195 storage cases with their stated non-additive attribution.
- [x] Execute the unmodified older format5 reader's old-contract positive control / new-contract nonmutating refusal; retain its exact source/binary/schema provenance and three default-ignored gate attribution. Pass strict Clippy, formatting and unchanged final input hashes after the test-only borrow cleanup.
- [x] Connect portable preference records to the [Worker](#portable-worker-integration) and [Buddy command](#shared-preference-one-shot-command-increment). Follow [Manager integration](#shared-preference-manager-and-backend-command-integration) separately.

## Portable raw-parent correction

- [x] Preserve a valid single-parent positive and correctly rehashed original `[P, P]` failure through both projection and actual Store admission; share one raw portable check before typed set normalization, source `76095e7`.
- [x] Pass 26 portable configuration / 195 storage cases with 3 explicit default ignored gates, strict Clippy/formatting and unchanged three-file correction hashes; preserve independent Worker drafts outside the correction and keep prior old-reader evidence at its original source.
- [x] Obtain the requested independent narrow re-review and coordinator publication at source `76095e7` / Docs `81667ed`; this correction changes no contract fingerprint or live admission rule.

## Portable Worker integration

- [x] Extend the existing additive catalog and selected publication/receiving route to the typed portable preference owner, preserving original genesis/proposal/receive custody and exact raw record bytes; do not create another Worker or silently seed an empty declaration.
- [x] Exercise explicit local edits and passive second-Store receiving, competing first declarations with losing-history retention, original activation-before-checkpoint recovery, and foreign-custody refusal at a known empty mapping through the actual Worker/local HTTP fixture.
- [x] Verify source `993236a` with 195 default-feature storage cases / 3 existing ignored gates, including all four Worker cases; pass strict all-target/all-feature Clippy, formatting and unchanged seven-file input hashes.
- [x] Obtain independent source review and coordinated publication of Worker `993236a` / Docs `01add2e`; hosted successor CI stays with the coordinator and is not implied by publication.

## Shared preference one-shot command increment

- [x] Implement strict fixed stdin Inspect/Edit/Status dispatch with existing-only Store custody, bounded private views and sealed production qualification before credentials.
- [x] Re-admit exact current mode/group/key/binding/epoch/generation/raw Config plus selected token or fresh qualified root/catalog absence under ordered gates; preserve established selected offline use and keep all provider publication/adoption in the existing Worker.
- [x] Prove historical local Initialize/Commit receipt, original predecessor and guard/patch/result-bound revision for Status without current mode/configuration admission, patch retention, a second index or Edit replay.
- [x] Validate unchanged source `b90b2a5`: 209 all-feature storage cases /3 existing ignored, including ten command cases; 26 portable configuration cases; 13 binary argument tests and 3 actual CLI cases; strict Clippy/formatting and nine frozen input hashes. Preserve earlier failures/pre-refinement evidence separately.
- [x] Obtain coordinator independent source/profile review of the bounded command and constructor correction; no full parent closure follows.
- [x] Complete coordinated publication of the bounded command/correction/test batch with green Buddy `23f7a70` / Docs `6f0ced3` / Manager `457d2278` hosted checks; these results exclude the effective consumer increment.
- [ ] Close the actual Buddy/Manager editable-command parity gate with the domain owner; source HTTP adapter cases and synthetic executable Status custody do not imply positive executable Inspect/Edit or live qualification.
- [x] Complete effective preference consumption and joined selected-memory admission at model handoff and result publication in the reviewed Writer `c249fa9`, Reader `2ba9124b` and Source3 notebook `958cacf2` routes. Exact-revision hosted validation passed for [Writer](https://github.com/s116821/ReMarkableBuddies/actions/runs/42422528662), [Reader](https://github.com/s116821/ReMarkableBuddies/actions/runs/42432701119) and [notebook](https://github.com/s116821/ReMarkableBuddies/actions/runs/43544477417). Positive installed command parity, installed Reader/native qualification, separate researched-answer receiving and the existing handwriting/live-provider gates remain open. Selected-memory inputs are pinned with effective preferences; this does not introduce portable memory settings.

## Constructor checkpoint allowance correction

- [x] Reproduce the uncharged constructor checkpoint reread with a boundary that actually reaches four provider GETs on the uncorrected implementation before exhaustion.
- [x] Reserve that second bounded checkpoint read in the same original request allowance before credential opening in source `143eb62`; pass all eleven command cases, strict lint/formatting and unchanged two-file hashes, with the same boundary making no additional provider request.
- [x] Obtain the requested independent narrow review of the constructor correction; retain prior broad/executable evidence at its original source.
- [x] Complete coordinator publication of that accepted correction in the green `23f7a70` bounded batch.

## Actual producer to Worker transfer regression

- [x] Connect actual admitted first Edit to Worker publication, second-Store Joining/receive, offline reverse Edit and transfer back with exact membership, no passive POST and local-versus-imported original receipt proof, source `23f7a70`.
- [x] Pass all twelve command cases including the independent constructor boundary, strict lint/formatting and the unchanged single test-file hash; keep the two different earlier eleven-case runs separately attributed.
- [x] Obtain independent review and coordinator batched publication of this test-only increment, with successful hosted checks at Buddy `23f7a70`, Docs `6f0ced3` and Manager `457d2278`; effective consumer implementation is excluded from that finite batch.

## Effective selected Writer consumer increment

- [x] Factor current preference admission into a private typed request snapshot using exact raw Config and selected/qualified-absence pins; serialized guards and optional settings cannot create it.
- [x] Join Writer, preferences and optional selected memory at the existing owned model submission and result transaction, without nested gate acquisition or holding domain gates across the long model response wait.
- [x] Connect the actual selected Writer command before new-work policy/credentials while preserving original-only recovery and all local settings outside the portable allowlist.
- [x] Verify changed pins, disabled policy, delayed/lost/canceled model submission, original recovery and result refusal through the real adapters; report modeled versus live evidence and keep broader consumers/native/provider gates open.
- [x] Obtain coordinator independent final source review, coordinated publication and hosted checks for the Writer consumer increment. [Review](https://linear.app/magentumdragon/issue/REM-52#comment-1b3c1f43-c5d3-4c26-8013-f45dd6c90073) and [terminal CI](https://linear.app/magentumdragon/issue/REM-52#comment-6a62407f-12f2-43bf-afa7-3a83e57056d9).

## Installed resident Reader input

- [x] Independently review the [selected Reader precode](selected-reader-resident-input.md) and reconcile the final Writer submission API.
- [x] Verify received pure and mixed document custody, selected Prepared capture and receipt, and original-only recovery with local Store and Worker fixtures.
- [x] Exercise all three guarded Reader model stages through Generated using identical captured bytes, effective preference invalidation and joined selected memory in the local fixture.
- [ ] Verify the installed input-only constructor, effective admission at startup and each genuine release, repeat and interruption behavior, and ordinary LocalOnly behavior on the qualified runtime.
- [ ] Verify the first shared Reader reply writes one formatted exchange to the newly bound page. Check exact saved completion after reopen and no replay after an uncertain write, then repeat on the supported installed profile.
- [x] Verify the shared first opening with a modeled stock receiver. Check a one-page notebook, the exact stock-assigned successor and durable selected receipt before a provider call, and an unconfirmed append without binding or replay. Keep the physical saved-source and page-first Reader trial on 3.29.2.1 open. [Focused Linux test](https://github.com/s116821/ReMarkableBuddies/pull/430#issuecomment-7585821813).
- [x] Verify in the Linux installed-service fixture that a new release after confirmed deletion of the stock Buddy page starts a distinct selected conversation with an empty prior transcript. Absence alone authorizes no append. Reopening retains the original history and the new saved reply. [Focused Linux evidence](https://github.com/s116821/ReMarkableBuddies/pull/431#issuecomment-7586109284).
- [x] Verify one sanitized first-page failure reply in the Linux installed-service fixture, covering both provider stages, local failure before dispatch, retained source and verified question, and no keyboard write after navigation. [Exact-head evidence](https://github.com/s116821/ReMarkableBuddies/pull/427#issuecomment-7584794787).
- [ ] Verify the shared Reader failure reply and the moved-page refusal on the supported physical runtime.
- [x] Verify the [modeled installed Reader follow-up after unresolved delivery](selected-reader-followup.md), including the selected placement and uncertainty controls. Actual corrected-history and physical evidence remain open in the linked checklist.
- [ ] Independently review the paired source and contract, reconcile current hosted evidence and complete the later Main-owned installed Reader qualification.

## Selected Reader source retrieval and research

- [x] Independently accept the original-PDF producer portion of the [researched Reader precode](selected-researched-reader.md): cancellable same-binary processing, complete source/index identity, actual read reservations and short checks under shared gates. This accepts a source contract, not implementation or installed activation.
- [x] Accept the remaining researched-route precode: strict agreeing intent from the existing independent readings, unchanged question and ordinary gesture/Writer arbitration, frozen effective policy, answer-credential eligibility and deferred research-profile admission. This accepts the source design only; implemented receiver, hosted, live-model and installed qualification remain open.
- [x] Implement the read-only installed source producer and owned processing lifetime. Bind original bytes, active-page redirect and complete normalized index key to the exact admitted capture; reject changed, ambiguous, unsupported or absent source without source-less fallback.
- [x] Connect the actual selected receiver after fresh Interpret to exact request/history, one bounded source query and the existing selected-memory result. Preserve ordinary public types and their selected-memory refusal.
- [x] Preserve handwritten no-web intent and effective saved policy through both independent readings and every later handoff. Refuse disagreement/ambiguity, retain the exact question and existing gesture/Writer arbitration, and qualify zero-web behavior without introducing another gesture. A missing search profile must not block an agreed opt-out; ordinary APIs and prompts remain unchanged.
- [x] Integrate four ordered one-use model/research stages within the original deadline and read reservations, with owned cancellation, actual guarded submission and no legacy-enrichment replay on this route.
- [x] Validate captured citations and retain useful references in the single Generated text; join source, selected preferences and memory at publication and recover only the original acknowledgment after uncertainty.
- [ ] Exercise the actual resident receiver and source producer in hosted fixtures: source swaps and redirects, exact-key zero matches, unchanged request/history, pure/mixed/empty memory, opt-out and unavailable research, cancellation/deadline/read exhaustion, changed selection and lost acknowledgments. Preserve the ordinary controls.
- [ ] Obtain independent paired source review and exact-revision hosted validation, reconcile modeled versus installed/model qualification, and retain explicit remaining work for follow-up source inheritance and unsupported formats. Do not close the broader Reader or shared-sync parent from this first PDF increment.

The four receiver/policy/stage/publication source tasks are accepted at Buddy
`db7d19709aa41c578b81cf435091d405ffde3ea0` with [full hosted CI](https://github.com/s116821/ReMarkableBuddies/actions/runs/43595038270).
Checks passed 1,302 library tests and ten mandatory composed groups covering
33 authored subcases. Build and retained-command emulation also passed.
The remaining fixture task includes unfinished active-parse/kernel-resource
evidence; installed source authority and live model behavior remain separate.

- [x] Verify selected stock notebook web research through the installed stock receiver fixture. After four completed exchanges, the fifth question researches with the three most recent exchanges, uses the exact saved source and selected binding, and saves the reply in the same exchange. Disabled and handwritten no-internet skip lookup. A policy change during lookup prevents publication of the stale answer. [Combined Checks at 4674fbd3](https://github.com/s116821/ReMarkableBuddies/actions/runs/48984016672/job/150663274227).
- [ ] Verify selected stock notebook research with the approved live model and on the supported tablet.

### Installed bound Shared handwritten Reader

- [x] Connect the ordinary installed bound Shared handwritten Reader to the existing research policy after it saves the interpreted question. Use its retained source capture, explicit per-question internet intent, selected binding, eligible history and web-budgeted memory. Guard lookup and answer with the existing selection and request checks, including superseding input. Disabled and explicit NoInternet skip lookup. Required lookup failure keeps the saved question and uses the existing failure path without answering.
- [x] Source review confirmed question staging before lookup. Hosted checks confirmed the saved question and Required lookup before the answer, Disabled and NoInternet skipping lookup without search credentials, and HTTP 503 retaining the failed question and exact saved notice without an answer-model call. [Buddy implementation #793](https://github.com/s116821/ReMarkableBuddies/pull/793), [fixture corrections #794](https://github.com/s116821/ReMarkableBuddies/pull/794) and [hosted Linux checks](https://github.com/s116821/ReMarkableBuddies/actions/runs/52439966927/job/162220432690). The job also passed the existing opening, reuse, provider failure, marked-only and separate stock Reader controls. Lookup used a loopback fixture. Typed Reader, Writer, Local, PDF and the separate stock notebook route are outside this change.
- [x] Verify hosted preemption during Required lookup. After a loopback peer receives the request, the fixture retains a real selected Store successor against the modeled saved question. The client closes the request before any HTTP response. Reopening retains the original question and correction with one insertion and no answer-model call, Assistant turn or stale failure. [Buddy #795](https://github.com/s116821/ReMarkableBuddies/pull/795) · [Hosted Linux checks](https://github.com/s116821/ReMarkableBuddies/actions/runs/52450127656/job/162254170173).
- [ ] Verify native Submit/Return during lookup on the installed editor and complete the approved live-provider and tablet trials. The hosted fixture models the saved page and submits through the Store. It does not exercise a live editor or answer the typed successor.


## Ordinary Reader follow-up source inheritance

- [x] Independently review the [ordinary follow-up contract](ordinary-reader-source-followups.md) and dispatch delta before implementation.
- [x] Connect the opt-in ordinary PDF/no-document follow-up to one captured evidence preparation and whole-source query. Preserve named inheritance, identical-byte reindexing, deliberate retargeting and explicit no-document while refusing changed original bytes before query or model submission.
- [x] Reuse prepared history, passages and verified images through fresh evidence acknowledgment, guarded answer, Generated and existing output ownership. Verify stale, conflicting and uncertain publication boundaries without replay in the ordinary PDF/no-document composition.
- [x] Qualify the composed ordinary PDF/no-document path in hosted CI against the paired source, including a second follow-up and exact source locators. Retain installed selected resumption and live source admission as separate work.
- [x] Independently review and implement the ordinary EPUB admission extension. Reuse the existing normalized spine Index and exact original archive digest. Verify one hosted composed follow-up with an exact section locator, changed same-ID archive refusal before retrieval/model and modeled source-currentness loss. Keep installed and notebook source admission separate.
- [x] Independently review and integrate default-required research into the existing [ordinary source-aware follow-up](ordinary-reader-source-followups.md#research-in-the-same-source-aware-follow-up). Verify current-question NoInternet and saved Disabled with zero web acquisition, owned Required success and refusal, exact attached context and validated citations, and original-only uncertainty handling in the existing hosted receiver fixture.
- [x] Review and qualify the [supplied notebook implementation](ordinary-reader-source-followups.md#supplied-notebook-admission) in the existing hosted receiver. The path reuses ordinary Source3, independently admitted complete supplied-set OCR and the exact Index key. The hosted fixture covers explicit selection, named inheritance, page/range, unverified OCR, refusal of changed, partial, missing or stale input, structural readback, and verified PNG attachment correspondence. Buddy `89d2839987849c69a00035ee75d4491f243691b0` passed [full hosted CI](https://github.com/s116821/ReMarkableBuddies/actions/runs/43629763711), including the actual Store/Index fixture and 1,312 library tests with no failures. Package integration used ARM emulation; installed source admission, physical whole-notebook coverage and live OCR remain open.

The three PDF/no-document source and hosted tasks are accepted at Buddy
`5ce177e7e510bdb41fc3329a26de679efbfc910d` with [full hosted CI](https://github.com/s116821/ReMarkableBuddies/actions/runs/43598847099).
Checks passed 1,303 library tests, including the composed repeated-follow-up
case, and all ten existing researched groups. Build and retained-command
emulation passed; those packaged checks do not establish native qualification.
Live source admission, installed selected resumption and the broader Reader
change remain open.

The EPUB source and hosted task is accepted at Buddy
`7f961fb23aa9310e6283a9600246e47ca99f97bc` with [full hosted CI](https://github.com/s116821/ReMarkableBuddies/actions/runs/43602485020).
Checks passed 1,304 library tests, including the composed EPUB follow-up,
and all ten existing researched groups. Build and retained armv7/aarch64
emulation passed; native qualification remains unproven. Installed and notebook
source admission, live model behavior and the broader parent remain open.

The ordinary research source and hosted task is accepted at Buddy
`b97e0ea81e4a75c8990d70a3aaf50194639284a9` with [full hosted CI](https://github.com/s116821/ReMarkableBuddies/actions/runs/43606363722).
Checks passed 1,306 library tests, zero failed and 55 ignored, including the
composed research and complete ordered prompt-bound cases. The retained
PDF/no-document, EPUB and all ten selected researched groups also passed.
Build and retained armv7/aarch64 emulation passed. Fault injection covers
uncertain evidence publication, and the Required cases cover same-operation
replay refusal. The later lost Generated acknowledgment gate has source review
only; no separate fault was induced after successful research. Live-provider,
native input/output, installed source admission and parent acceptance remain
open.

## Ordinary data snapshots for isolated backup

- [x] Reuse the format-1 archive collector, validation and writer under a same-Store current isolated lease. Skip empty history and publish the marker only after verified objects.
- [x] Round-trip committed history and exact screenshot bytes through the existing inspector and ordinary restore to a distinct actor. Local Windows fixtures at Buddy `9f5bfe0` cover media omission, missing/corrupt promised media, wrong-mode/Store/stale leases, empty input, owned-root overlap and exclusion of private configuration and credentials.
- [x] Obtain independent paired review and coordinator publication of the snapshot increment at Buddy `9f5bfe0`. Keep portable configuration inclusion, cloud binding/publication, Manager download and replacement restore open.

## Portable preferences in ordinary isolated backups

- [x] Review the [package composition and import policy](isolated-portable-configuration.md), including the exact artifact capture, marker schema and empty-history behavior, before editing runtime code.
- [x] Prepare and inspect a package from the same locked ordinary format-1 history and one exact saved declaration capture. Buddy `54fc5a2` Windows fixtures verify byte identity, exclusions, no-work, strict membership/version/hash/validation refusal, before-marker interruption, and original-marker observation after publication.
- [x] Exercise the verified components through existing ordinary data restore and independently confirmed portable import on a distinct destination actor. Buddy `54fc5a2` Windows fixtures verify stale/swap refusal, untouched destination-only declarations, and separate outcome reporting.
- [x] Independently reviewed the bounded `54fc5a2` package increment as composed in Buddy `95b7544`, with paired Docs `1606f475`; no findings. The exact Buddy [Linux Checks](https://github.com/s116821/ReMarkableBuddies/actions/runs/43558125345/job/132335556112) pass all four package tests, including the Unix-only lost rename-acknowledgment fault, original-marker recovery and replay refusal. Full source CI and paired Docs CI pass. Installed/provider/device and Manager transfer qualification remain separate.
- [ ] Keep additional archive generations, provider publication and the Manager replacement workflow open pending their own acceptance.

## Enable isolated backup after local notebook use

- [ ] Verify a normal Reader or Writer first use, the subsequent explicit mode choice, and a further local edit after reopening Buddy. Inspect the original and later data in a data-only format-6 package. Retain format-1 compatibility and shared-store refusal.
- [x] Connect Manager’s explicit backup choice to the tablet’s saved grant binding and original mode token. Recheck the binding at confirmation and keep cloud storage preparation separate. [Manager setup review with simulated tablet replies](https://github.com/s116821/ReMarkableBuddiesManager/pull/95#issuecomment-7296688130)
- [x] In both Manager editions, verify that backup review reports saved credentials without claiming a live Google check. Confirm the chosen mode before separately reviewing storage preparation. [Manager #137](https://github.com/s116821/ReMarkableBuddiesManager/pull/137) used simulated tablet replies.
- [ ] On a tablet connected by USB, verify the saved choice before provisioning, original-device restore and separate confirmation for portable preferences.
- [x] Restore a notebook onto an empty Store with a different actor through the Buddy command. Verify the original turn and image after reopen, preserve the original author of imported feedback, append a turn under the new actor, and export both turns again. Verify that interruption before activation preserves the previous generation and that startup recovers the original plan after interruption before or after activation. [Command and recovery results](https://github.com/s116821/ReMarkableBuddies/pull/261#issuecomment-7296026057)
- [x] Exercise the same-tablet restore in the Windows browser and the replacement-tablet confirmation in Electron using sample backups and tablet responses. Verify that the status check reuses the confirmed request. [Manager UI results](https://github.com/s116821/ReMarkableBuddiesManager/pull/94#issuecomment-7295668401)
- [ ] Verify on a connected replacement tablet that restoring the notebook does not repeat imported native actions or note exports.
- [ ] Exercise the connected provider and installed wired flows before closing the enclosing backup requirement.

## Ordinary isolated backup publication

- [x] Review the [publisher proposal](isolated-backup-publication.md), namespace verification, original-attempt state, and ordinary runtime ownership.
- [x] Exercise the verified package through the existing Worker scheduler and Drive adapter with an injected, qualified fixture binding. Buddy `41dbeb4` Windows fixtures verify marker-last upload, exact package reconstruction, bounded exact-ID recovery, verified media coverage, a saved Config change during capture, and pending work after the frozen revision settles.
- [x] Admit ordinary format-1 startup to its isolated publisher gate without relying on legacy sync or selected-group admission. Buddy `41dbeb4` verifies offline startup and local-memory Dispatch with an absent Drive credential. Production publication requires supported root provisioning.
- [ ] Verify root/bootstrap and live provider eligibility independently. Keep remote retention, additional generations, and Manager download and explicit restore open.

## Ordinary isolated root provisioning

- [x] Review the [provisioning proposal](isolated-root-provisioning.md), public host command and Manager boundary, private reservation and checkpoint, epoch behavior, and Worker constructor.
- [x] Connect the versioned host control to an existing format-1 Store and trusted provider adapter. Buddy `00e45e6` localhost cases verify generated-ID persistence, exact readback, stale observation and a lost creation acknowledgment.
- [x] Verify current-epoch Worker admission through the existing scheduler, missing/corrupt custody refusal, unchanged inspect wire and a new root on leave/re-entry. Buddy `00e45e6` covers current/historical/unqualified mode reports and retains the format-1 offline runtime admission.
- [x] Recognize the fixed private isolated checkpoint layout in both offline storage inventory scanners. Buddy `ca5172b` includes the Linux successor and symlink fixtures for hosted execution.
- [x] Preserve ordinary local operation when an isolated checkpoint, lock, staging or session path is blocked. Verify the valid last marker stays visible in redacted recovery health.
- [x] Confirm the Linux-only successor inventory and no-follow fixtures in hosted CI for the composed source. Buddy `9d68e5c` passed full run `43526582411`; its host log records all three isolated inventory/layout/no-follow cases passing. Later Writer changes do not modify these scanner files; final composed CI remains separate.
- [ ] Qualify the installed application and protected grant separately against an authorized provider, with independently scoped execution and evidence. Keep production disabled until that qualification exists.

## Manager isolated backup preparation

- [x] Implement the host-private input and result validator against the accepted provisioning contract, preserving original identity, errors and historical currency. Focused fixtures include hashed original command-harness bytes plus synthetic adversarial cases; neither is provider or tablet qualification.
- [x] Reconcile original producer-emitted current, historical and unqualified frames without reserialization.
- [x] Independently review the [consumer contract](manager-isolated-backup-provisioning.md) and private validator. Manager `fdf8a8f` corrects typed-outcome, token/epoch continuity and redacted-parse-error findings; 13 focused tests include original Buddy frames.
- [x] Extend the existing fixed wired mode transport with provisioning-only deadlines, original-byte forwarding, identity/framing checks and cancellation. Independent review and 12 Python/3 Node child tests pass; no live command was run.
- [x] Connect the privileged host service with original request retention, bounded ownership and explicit original-only recovery. Manager `cef7f50` has independently reviewed service/storage and browser/Electron bridge source; 38 private, child, service and loopback tests pass. Actual shared UI and platform storage qualification remain separate.
- [x] Connect and independently review the shared browser/Electron review, prepare and original-recovery UI. Manager `eb0cc55` passes all 47 focused private/child/service/loopback/controller tests, scoped lint and TypeScript checks; completed backup and runtime health remain separate observations.
- [x] Manager `61f1887` passed the isolated-root provisioning UI fixture against development and production browser assets and source and packaged Electron on Windows and Linux, using synthetic replies. Windows also passed the actual broad NTFS grant refusal and isolated-writer lock release controls. The [Linux](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43560801971/job/132353752711) and [Windows](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43560801971/job/132353752749) jobs qualify these host fixtures, not live provider or wired execution.
- [ ] Complete coordinated source/Docs checks and separately scoped provider/wired qualification before release.

## Selected notebook publication custody

- [x] Review the existing producer's publication boundary and the bounded [correction](shared-worker-integration.md#notebook-publication-custody-correction). Reuse the accepted Source3/plan/stage producer and existing guarded commit API rather than reopening its completed implementation.
- [x] Retain a failing actual-producer regression after successful phase prechecks, then pass original phase reads and pure cancellation/cutoff checks through begin, prepare, result and final-draft commits. Independently reviewed source `549f05fb`, integrated as `893c6912`, retains both observed pre-fix failures and passes 9 actual notebook cases, 5 underlying guarded-Store checks and strict Clippy in the existing Linux cache.
- [x] Review exact source for late marker refusal, original read exhaustion, healthy multi-Map/Reduce within unchanged reservations, original-only recovery, memory/winner interlocks and lost acknowledgments. The callback runs inside the publication mutex; no forced contended wait or real elapsed timeout was tested.
- [x] Verify the composed source in hosted CI and publish this increment with the existing coordinated change. Published `958cacf2` contains the reviewed phase fence and passed full hosted CI `43544477417`; the separate predecessor-fixture failure and correction evidence remain preserved. This does not close native or wider feature acceptance.

## Historical disconnected inspection fixtures

The completed checks below describe the retired desktop cloud client.

- [x] Reconcile the existing authentication, isolated V1 publisher and ordinary restore contracts; record the bounded [reader design](manager-isolated-backup-reader.md) before implementation.
- [x] Implement and independently review the private read-only reader and focused source/fixture checks. Both author and coordinator ran all 11 cases successfully; the fixtures are source-derived synthetic JSON, not retained Rust producer bytes or cross-language qualification.
- [x] Connect and independently review the existing protected auth read boundary and private asynchronous host. Manager `67045d0` preserves original protected digests, generation, expiry and operation references; 28 focused auth/host/reader cases pass, with the existing Linux-only permissions case skipped on Windows.
- [x] Implement and independently review the unbound six-method Drive read transport. Fixed GET routes/projections preserve original raw bytes and bounded object streaming; no redirect, retry, refresh or production factory activation. All 54 author transport/reader/coordinator/host cases pass; the coordinator independently reran all 11 new loopback transport cases, including request-close/abort and zero-byte controls.
- [x] Independently review the shared inspection/selection UI. Manager `f9b4bd7` passes seven coordinator controller tests, scoped lint and TypeScript no-emit; its source-derived fixture explicitly avoids tablet observation and checks its owned profile before cleanup.
- [x] Finish independent browser/Electron bridge review. SCRAPPY identified two lifecycle gaps in `c900c05`; correction `a4dc16e` binds incomplete HTTP bodies to the original document and invalidates Electron backup state on trusted main-document navigation. Root retained the failing full-helper regression, then passed all 16 focused checks; SCRAPPY independently accepted both corrections.
- [x] At Manager `61f1887`, both hosted Integration jobs passed disconnected inspection and selection in the source browser helper and Electron, and in the retained packaged Electron and browser-helper modes, using synthetic provider frames. Coverage includes Electron reload during a pending read and after selection. The [Linux](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43560801971/job/132353752711) and [Windows](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43560801971/job/132353752749) results leave provider/wired qualification and later reader/restore-owner quit changes separate.
- [ ] Qualify status from a connected tablet, the existing package verifier with tablet-supplied bytes, and an explicit restore to the selected target.

## Selected isolated backup download and existing oracle

- [x] Trace the existing marker, producer inventory, complete package oracle and ordinary restore/preferences seams; record the [bounded download contract](manager-isolated-backup-download.md) before implementation.
- [x] Expose the existing full package oracle through the narrow offline archive command and test actual exported producer bytes, corruption, extra membership and wrong-marker refusal without Store/network/runtime activity. The normal CLI additionally verifies stdin/file framing using real ordinary/portable exports with a fixture-assembled outer marker; it does not replace actual isolated-producer evidence or establish shipped host-verifier qualification.
- [x] Implemented the private selected-download coordinator with original selection and grant checks, bounded streams, private staging and a trusted verifier seam. The reviewed `826be13` composition and Manager `61f1887` [hosted Checks](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43560801971) cover exact EOF, size and digest, stale authority, and checked retirement. The actual protected read binding and production enablement remain open below.
- [ ] Independently review and compose the actual protected read binding, staging and qualified verifier runner before enabling download in the shared UI; unavailable infrastructure must remain truthful.
- [x] Share one private backup composition between Electron and the packaged browser helper, preserving the original selection and joining inspection predecessors, protected guard opens/closes and download work before shutdown completes. Reviewed Manager `826be13` passes 30 focused composition/host/helper checks independently; the author's broader focused suite has 77 passes and one Windows-inapplicable permission case skipped. Production read factories remain unbound; the selected action source is tracked below.
- [x] Add the explicit selected Download and verify action, preserving original ownership, expiry and private staging through cancellation, navigation and late replies. The closed verified summary distinguishes omitted media from interruption; lost cancellation replies retain cleanup uncertainty only in the current view. Root independently passes 51 focused controller/composition/host/helper checks; the author's broader focused suite passes 78 plus TypeScript and scoped lint. Both hosts recheck caller/document authority after awaiting results. Production registration and installed/provider qualification remain open.
- [x] Connect one private verified-source handoff to the existing ordinary restore Prepare/Confirm/Status owner, preserving original digest, target and destination custody and joining cancelled work before stage retirement. Root independently passes 50 focused ordinary restore/composition/download checks; the author reports 80 focused passes and scoped lint. The destination stager is synthetic; production transfer, provider registration, preference preview and clean/replacement bootstrap remain separate.
- [x] Join the private restore owner's destination retirement in both existing host shutdown paths and carry its reduced cleanup uncertainty through the existing trusted close result and shutdown logs. Preserve the manual restore protocol and original uncertain Apply reconciliation. The author's 46 focused helper/composition/ordinary-restore tests pass; Root independently passes the same suites and scoped syntax/lint checks. Both restore owners, backup and active quarantine are held in source fixtures, including synchronous and asynchronous failure.
- [x] Execute the retained packaged Electron and browser-helper quit fixtures against the current shipped bytes. Reviewed Manager `54ac650` passes [full hosted CI](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43579312886), including both [Linux](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43579312886/job/132409682711) and [Windows](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43579312886/job/132409682740) packaged modes. The original two restore owners hold repeated quit until retirement; the retained child then closes with exit zero. The prior disposed Playwright process lookup failure remains historical evidence. These host fixtures do not activate the public cloud-to-restore consumer or establish tablet behavior.
- [x] Expose bounded reads of the exact verified source inventory through the existing staging broker, preserving sealed file custody, original length/digest, deadline and joined cancellation. Root passes 38 composition/download cases and eight Windows staging cases, with three Linux-only skips; the author reports the same 46-pass aggregate and scoped lint. Independent review's refused/non-true close-acknowledgement finding is corrected and re-reviewed: only exact success confirms closure; otherwise the original broker is stopped and joined before reader ownership clears, with cleanup uncertainty retained. The fault fixtures reproduce the original failure and hold child exit to verify the fix. No new destination adapter, target-runtime dependency or production registration is introduced.
- [x] Complete current-source Linux broker execution and retained Windows/Linux packaged checks for the reader at Manager `54ac650`. [Hosted Checks](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43579312886/job/132400462677) passes the actual Linux broker EOF/serialized-read control; [Windows Integration](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43579312886/job/132409682740) passes the native Windows control, and both packaged host modes pass in each Integration job. Canonicalizing only the fixture corpus path fixes the earlier trailing-separator failure without weakening staging identity or byte assertions. Remote completion and checked destination release remain separate; local source reading does not establish a wired uploader or target runtime.
- [x] Gate the existing private V1 destination release on original Prepare/Apply reader completion at reviewed [Manager `6e19e5b`](https://github.com/s116821/ReMarkableBuddiesManager/commit/6e19e5b70da08743ff5f363a589904ae3c74c076): mark possible reads before submission, settle only a strictly parsed authenticated terminal report, withhold deletion on ambiguity and preserve unknown Apply Status independently. Reuse joined maintenance admission; manual/notebook protocols, Buddy commands and production registration are unchanged. Hosted execution remains the next task.
- [x] Verify that gate in the existing hosted owner, actual supervisor and authenticated loopback transport fixtures, including lost/malformed/cancelled replies, missing remote exit status, valid typed-unknown Apply, repeated disposal and competing admission. Manager `e71518c8d137352e52aa3124dc7dc350f3dc1d02` passes [full hosted CI](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43652739440), including both native Integration jobs and retained packaged host modes. The earlier failure and two-line fixture correction remain distinct. These synthetic host results do not establish actual wired staging, remote cancellation or residue reclamation.
- [x] Build and qualify the source-pinned normal host oracle on Windows/Linux, preserve its identity/hash/notices and package mode, and exercise retained Electron and browser-helper paths without a new Buddy release asset or runtime installer. Manager `61f1887` [full shipping-input CI](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43560801971) passes Build and both native Integration jobs, including the Linux ZIP execute-mode correction from `61ff362`. Current reader/shutdown changes retain their separate checks above.
- [x] Close Windows original-resource custody with the narrow lock-only helper and actual loader/reparse/write/rename/cancel/timeout qualification. The guard from `5c40643` passes all three native Windows control groups in the [shipping-input Windows job](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43560801971/job/132353752749). Product factory registration and installed/tablet evidence remain separate.
- [x] Correct Windows staging creation without weakening protected-storage admission. Independently reviewed Manager `35ae38f` supplies the existing explicit owner/protected DACL to directory creation and preserves original/cleanup failures separately. Four focused Python and two local Node checks passed; five platform-dependent Node cases were skipped in that original local run. Hosted `1c97d5f` failed staging before verifier execution; later shipping-input `61f1887` passes the Windows staging and retained-verifier controls. The original failure remains distinct.
- [x] Retain source-attributed synthetic actual-isolated-producer fixtures without manually assembled markers. Buddy author `efb05505` is published unchanged as `f4f1b9a`, with the same source tree; Manager `b072223` retains the two original package closures and unaltered reproduction/byte receipt.
- [x] Exercise the real retained oracle through Manager's verifier on both platforms. Original Manager `1c97d5f` [Linux job](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43550507976/job/132313086563) passed 14 archive tests and actual-producer controls. The later Windows run's 11 passes/one negative-path fixture failure remains historical evidence; Buddy `95b7544` fixes that fixture without relaxing the selector. Shipping-input Manager `61f1887` [Linux](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43560801971/job/132353752711) and [Windows](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43560801971/job/132353752749) now pass the precompiled native command, actual-producer verifier and original packaged-byte preservation checks; Windows reports 12 archive tests passed. These results do not establish current reader/shutdown composition or installed/tablet qualification.
- [x] Extend the existing bounded ZIP observer for embedded oracles, preserving pre-1.0 legacy downloads and accepting valid future dependency pins while enforcing trusted exact candidate inputs. Independently reviewed Manager `4c2643d` preserves the response, asset inventory and quarantine-only authority; its follow-up coverage appears below.
- [x] Bind original notice inventory and bytes through that same bounded reader and assembly readback. Reviewed Manager `9adc72b` preserves the ordinary runtime response. All 56 Python 3.12 observer fixtures and six altered/missing/extra notice cases passed locally; shipping-input `61f1887` also passes actual packaged-byte verification on both hosts.
- [x] Identify and independently verify the original SDK 10.0.10240 / setup 10.0.26624 license and third-party notice carrier for the separately selected Universal CRT. Add both distinct, hash-bound raw RTFs to the existing vendor notice mechanism; retain the publisher's static-library redistribution reference separately. Historical notice attribution and `61f1887` packaged-byte verification are accepted independently of legal or installed/tablet conclusions.
- [x] Move final host dependency compilation to the existing Build job with maintained cross-build tooling, complete matching notices and retained native test inputs; verify the original packaged bytes in both Integration jobs without adding jobs, assets or repeated common checks. Full shipping-input CI `43560801971` at `61f1887` passes; the PR run correctly skips Release.
- [x] Qualify the retained package UI/session/lifecycle path for the explicit browser-helper launch mode at shipping-input `61f1887`. Both Integration jobs pass the actual packaged Electron/Chromium and browser-helper fixtures; the original source increment was `a488de7`. Later restore-owner quit and source-reader changes remain open above, and installed verifier composition remains disabled pending its own qualification.
- [ ] Complete exact wired handoff, existing explicit restore/preferences flows, clean/replacement admission and provider/platform qualification before full workflow delivery.

## Private preferences preview from an isolated backup

- [x] Independently review and implement the [private preferences handoff](manager-isolated-backup-download.md#private-preview-of-verified-backup-preferences) using the existing verified selection and portable Inspect/Prepare owner. Keep one maintenance admission through original source validation, joined cancellation and stage retirement before a reduced preview. Source accepted at Manager `26877e8808861046b7378038aa304b8c636495fb`; hosted execution remains the separate next task.
- [x] Verify the existing hosted composition with the exact portable member, original target, Busy and stale refusal, no-change and explicit Confirm, no competing owner during a held read or command, repeated close and reported cleanup uncertainty. Manager `26877e8808861046b7378038aa304b8c636495fb` passes [full hosted CI](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43634084071), including all 14 authored composition subcases and both native Integration jobs. Public registration, actual provider/installed qualification, the wired data destination and the later UI consumer remain separate.

## Manager preferences preview from a verified backup

- [x] Review the [browser and Electron consumer contract](manager-isolated-backup-download.md#manager-preferences-preview-from-a-verified-backup) for the exact selected pair and captured wired target, one shared host attempt, joined cancellation through retirement and still-ready-only discard. Preserve original Confirm and Status custody.
- [x] Implement the closed V1 bridge and the shared UI action. Manager `c8694e56b8fe9979c37a28dabf7163b9ddab3729` passed independent source review with the existing portable owner, local-only observation pause, one-shot source consumption and absent shipped namespace/staging factories. Hosted execution remains the next task.
- [x] Verify hosted controller and adapter races, the actual loopback and source Electron IPC paths with test-owned composition, and packaged default refusal. Manager `deae2f150dee56b51053c416003082eba4f2e1a6` passes [full hosted CI](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43643656430), including both native Integration jobs. Positive preview flows use synthetic provider and wired peers; packaged hosts preserve unavailable-preview refusal. Real provider and installed/wired qualifications remain separate.

## Buddy destination staging for isolated restore

- [x] Implement and independently review the [finite Buddy destination commands](manager-isolated-backup-download.md#buddy-destination-staging-command) at Buddy `dfd5d09ad6cdc3d9b3e2b0a3d868cd6841bdd23e`, preserving the existing package oracle and ordinary restore engine. The accepted source includes descriptor-owned partial cleanup within the original deadline and bounded real stdin; compile/runtime verification remains below.
- [x] Verify the actual CLI with producer packages and filesystem/process fault controls in hosted CI, retaining original failures and exact source attribution. Buddy `dfd5d09ad6cdc3d9b3e2b0a3d868cd6841bdd23e` passes [full hosted CI](https://github.com/s116821/ReMarkableBuddies/actions/runs/43655946337): Checks includes all five new stage-engine groups and 15 literal-stdin CLI cases, including the retained-producer round trip, EOF and deadline controls; Build and retained armv7/aarch64 Integration also pass. ARM execution is emulated. This does not qualify a tablet.
- [x] Preserve pre-receipt destination cleanup uncertainty in the existing ordinary owner's sticky disposal result. Manager `1f925377598f0e084f071c2a51db5ed9e1f216cd` passed independent source review with composed boolean/refusal and joined-disposal cases; hosted execution remains below.
- [x] Verify the pre-receipt warning correction and retained reader-completion cases. Manager `1f925377598f0e084f071c2a51db5ed9e1f216cd` passes [full hosted CI](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43654958927), including optimized Build and both original native Integration jobs. Checks has 1,310 Node passes and five skips; both platforms pass source/retained browser and Electron checks and the retained oracle against actual producer packages. These host fixtures do not establish tablet upload, residue cleanup or installed/provider qualification.
- [x] Compose and independently verify the narrow Manager streaming adapter with the original source handoff, wired identity, deadlines, preallocated stage ownership, sticky pre-receipt cleanup warnings and existing reader-completion guard. Reviewed fixture correction `f0fdbc3bdf65e8fcedf17830ed70f9fc62d5a084` passes [full hosted CI](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43659688652): 1,327 Node passes and five skips, the strengthened missing-EOF case, Build and both native Integration jobs. Preserve the earlier one-second fixture failure; the packaged/source host and retained producer checks do not qualify tablet staging. The initial bundle is 718.95 kB under the unchanged 720 kB failure cap. Production factories remain unbound.
- [ ] Qualify installed selectors, the actual private parent/mount layout, reserve and wired throughput on the supported target before production registration; complete the separately tracked real-provider and existing/clean/replacement workflows.

## Manager data restore preview from a verified backup

- [x] Independently review the [existing-target data preview contract](manager-isolated-backup-download.md#manager-data-restore-preview-from-a-verified-backup), including its closed V1 frames, shared preferences and data ownership, and transfer of authority to Ordinary Restore at Confirm. Root checked the frozen three-file design against Manager `f0fdbc3bdf65e8fcedf17830ed70f9fc62d5a084`; source implementation and hosted verification remain below.
- [x] Implement and independently review the path-free data preview action in both companions at Manager `6f9de504a1bc97ac460b104ade83ff0b47c27345`, with the existing verified backup handoff, exact target and still-ready editor. Cancellation joins checked retirement; the consumer association survives asynchronous Confirm until possible Apply, preserving the original unknown Apply Status and the manual/notebook flows. Hosted execution and the unchanged bundle budget remain the next task.
- [x] Verify the closed bridge and controller, source browser and Electron cases, retained producer and staged handoff controls, and packaged default refusal. Manager `124e845ecd0de09aff1f7867c9a4bc080196f1d1` passes [full hosted CI](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43679425787): Checks records 1,350 Node passes, zero failures and five skips; Build retains the unchanged 720 kB failure cap; both Ubuntu and Windows Integration pass. Source browser/Electron cases exercise Preview, explicit Confirm and original Status with modeled provider/wired peers. Actual packaged browser-helper and Electron refusal, retained producer verification and package-byte preservation also pass. Earlier bundle and fixture failures remain separate evidence. Provider, installed wired, and clean or replacement target qualification remain in the enclosing workflow tasks.


## First saved configuration for clean or replacement restore

- [x] Independently review the [fixed first-configuration contract](manager-isolated-backup-download.md#first-saved-configuration-on-a-clean-or-replacement-target), including the ordinary APK and current package replacement scope, no-replace publication, explicit target admission and original unknown outcome. Root matched the revised three-file handoff against Buddy `dfd5d09ad6cdc3d9b3e2b0a3d868cd6841bdd23e` and Manager `6f9de504a1bc97ac460b104ade83ff0b47c27345`; actual CLI refusal and private anchored implementation fixtures remain distinct from positive fixed-path execution. Resolve installed admission inputs with REM-41 before enabling either companion.
- [x] Add and independently review the bounded Buddy selectors at `c1dd74b23a1b9877aa46fccdde33a804b91ad28e` and shared browser/Electron setup action at Manager `2e093d44fc059113955e85407b4e4ae46807829f`. Reuse strict saved-config validation, guarded file operations and shared maintenance custody. Preserve preexisting files, verify successful original publication, and keep current Check read-only after uncertain Create. The Manager source requires explicit SSH EOF, consumes each admitted invocation and joins exact cancellation. Hosted execution and positive installed qualification remain separate below.
- [x] Verify exact source revisions and existing hosted checks. Buddy `c1dd74b23a1b9877aa46fccdde33a804b91ad28e` passes [full hosted CI](https://github.com/s116821/ReMarkableBuddies/actions/runs/43667490673), including actual CLI refusal of an alternate config path and nine Linux first-configuration cases covering fixed defaults, private-anchor filesystem behavior, and Initialize/Restore composition. Manager `124e845ecd0de09aff1f7867c9a4bc080196f1d1` passes both Integration jobs in the run above: modeled first-configuration reports in both hosts and the actual packaged browser-helper's unavailable frame, absent Create action and zero selector calls. The packaged browser assertion runs against the ASAR UI, separately from the source helper serving optimized assets. Positive fixed-path execution and real package/Stop, provider, target registration and installed USB requirements remain under tasks 26/443/470/490.
- [ ] Sync the verified as-built contract into the canonical specs and archive completed scope only in the coordinated Docs/code delivery. Leave the enclosing workflow open until its separately tracked qualification is complete.

## Drive setup on the connected tablet

The checked entries record earlier work, including the retired desktop grant. The connected acceptance case is below.

- [x] Implement support for a distributed public client ID in the shared host and exercise first sign-in from two empty profiles. The loopback provider issued separate grants, the private override retained precedence and a changed registration invalidated the read guard. Production registration and live consent remain in the connected test below.
- [x] Review and implement the [private tablet authorization purpose](manager-tablet-drive-authorization.md), preserving host credentials and reusing the existing maintained OAuth client. Independent review caught and verified correction of expiry during protected reads; 17 local Node tests pass with one existing Linux-only storage skip. Hosted and connected delivery remain below.
- [x] Verify independent tablet consent, matching account and scope, protected host credentials, expiry, cancellation and one-use V1 handoff. At Manager `ce6add73`, the [eight authorization cases](https://github.com/s116821/ReMarkableBuddiesManager/blob/ce6add73d884e2a06073233ef642a99a2a6c0e53/tests/drive-auth.test.mjs#L79-L202) passed in [hosted Checks](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43815665915/job/133127096084) using the Google OAuth library and a local test provider. Live provider consent and installation on the tablet remain open below.
- [x] Implement and independently review the fixed conditional Buddy credential writer, current USB target binding, original readback and uncertain-outcome recovery with the shared Backup & sync flow. Buddy `09fe8cb3` passes 28 Linux credential cases and [full hosted CI](https://github.com/s116821/ReMarkableBuddies/actions/runs/43798637261), including `drive_credential_cli_uses_fixed_stdin_and_local_only_custody` and the Git-dependent model-credential corpus. Manager source passes 29 host, loopback/bridge and controller cases, 14 Windows storage cases with two POSIX-only skips, scoped lint and strict Angular template compilation without generated output. The Electron handler cases use stubs; actual source and packaged UI, hosted and installed qualification remain below.
- [x] Verify the composed source, actual shared browser/Electron UI and original-input packaged checks in the existing hosted jobs. Manager `ce6add73d884e2a06073233ef642a99a2a6c0e53` passed [hosted checks, Build and Windows/Linux Integration](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/43815665915), closing the [compiled UI checkpoint](https://github.com/s116821/ReMarkableBuddiesManager/pull/76#issuecomment-6910729003). Provider/USB inputs remain synthetic; actual provider, registration, installed USB and connected restore qualification remain open below.
- [ ] Verify registration and browser consent through each Manager edition on a connected tablet. Verify tablet-owned renewal, recorded backup status, loss of current status on disconnect, and backup after Manager exits.
- [x] Exercise isolated grant removal and same-account reconnect after reopening the Store with a synthetic OAuth provider. Cover interrupted removal, mismatched accounts and older profiles lacking retained tablet evidence. [Buddy implementation and evidence](https://github.com/s116821/ReMarkableBuddies/pull/349)
- [x] With simulated tablet replies, verify that both Manager editions reconnect to the original backup without changing desktop bindings and show recovery required for older profiles. Source and packaged setup and reconnect runs passed on [Windows](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/53297829791/job/165071162660) and [Linux](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/53297829791/job/165071162413).
- [ ] Verify recovery and same-account reconnect with a real tablet and Google account, including on a computer without any previous Drive setup.
- [ ] Sync and archive only the completed connected behavior with the existing coordinated Docs, Buddy and Manager delivery.

## Newly opened selected Writer page

- [x] Run the modeled installed selected WriterCurrentPage entry through the lower-right release fixture with a newly created bound page. Verify the exact request and small draft display, the fixed notice for an oversized draft, and the exact Markdown and original source after Store reopen. Count recognition, source normalization and generation once each.
- [ ] Verify stale draft or selection, page edit or switch, and uncertain output suppress further page effects and never replay generation or output after restart. Keep the existing populated-page prepend limit separate. Cover export isolation with an instrumented negative control and verify physical RM2 presentation separately.

The hosted Linux test `installed_selected_writer_displays_its_first_draft` passed at combined Buddy `3094f53c4b65c2ba613356f8ec3b0a09f4b09572`. [Buddy #437](https://github.com/s116821/ReMarkableBuddies/pull/437) adds the presentation. [Buddy #440](https://github.com/s116821/ReMarkableBuddies/pull/440) corrects the test to distinguish the existing textless source-normalization admission from the authored request. The [host job](https://github.com/s116821/ReMarkableBuddies/actions/runs/48592994136/job/149317956822) exercised modeled stock page opening, input, saved scenes and provider replies. It verified the exact request and draft display on the assigned page, the fixed saved-history notice for the oversized draft, one handoff per model stage, and the original source and full Markdown after Store reopen in both cases. The previous run passed the visible and saved-scene checks and failed because the fixture expected two durable turns where the existing normalization admission makes three. [Previous host job](https://github.com/s116821/ReMarkableBuddies/actions/runs/48588376455/job/149301393150)

This fixture does not qualify physical RM2 presentation, an instrumented export negative control, or the Writer-specific page-edit, stale-selection and uncertain-write cases.

## Registered stock notebook paper

The [hosted checks](https://github.com/s116821/ReMarkableBuddies/actions/runs/52007897416/job/160803266495) verified mixed text and ink in one image, registered paper behind saved ink, and refusal of a missing template during rendering. Separate local and shared checks observed the page opening before the model request. The combined cases below still need to verify what reaches the model, what stays on the page and what gets saved.

- [ ] Exercise a handwritten question about typed words through the ordinary
  and shared Reader. Confirm the destination opens before the request, both
  layers reach the model in one page image, and a bound conversation page
  cannot start another source conversation.
- [ ] Check a mixed page with an unsupported layout. Confirm that no partial
  image reaches the model and that the owned, empty successor shows the
  existing failure message.

- [ ] Verify on a bounded stock fixture that Reader sends both the registered paper and saved ink, loads only the source template, preserves the Blank fast path, and refuses an unavailable template without sending ink alone. Verify that an owned empty successor shows one canned failure without retaining a question or image.
- [ ] Verify through the ordinary and shared stock entry points that the empty adjacent page keeps its stock template and opens before the first model request.
