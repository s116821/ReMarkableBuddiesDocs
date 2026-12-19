# Installed resident input for selected Reader

Proposed precode for the existing [document-scoped Buddy sync change](proposal.md).
Source baseline is Buddy `23f7a70b0b324f28cab7e755357fb07f4fdd435c`, delivered
Buddy main `cf568ae05af6a585babf349c1df8507febcfce32`, Docs156
`6f0ced3dbf9b75901dc4ffc6bcdc89c76367f0a1` and the Buddy lockfile's SDK v0.2.0
`a0c6480be6785480c2e0da76a3c06697a18efae4`. This leaf is a proposal pending
independent review and reconciliation with the final selected Writer API.
The implementation and verification belong in the existing Docs156/Buddy139
delivery.

## Scope and decision

Connect one genuine installed Reader release to a fresh selected Prepared
request and the existing selected Reader consumer, ending at a durable
Generated draft. Start with an already registered, current local document
aggregate. Support both conversation-only closures and mixed conversation and
document-memory closures. A fresh unbound conversation can start inside that
aggregate. First-document registration, choosing or resuming a Buddy-page
binding, native output and separate researched-answer receiving were separate from the original input-only slice.

The SDK already supplies the private, bounded Observe and CaptureSource
protocol. HistoricalCapture proves the original document/page/full-order
samples, image integrity and bounded dimensions. Its two samples do not prove
continuous content freshness. The selected storage receiver needs no new SDK
primitive for this input. Public Platform acquisition remains unsupported on the
committed unqualified adapter. Current native content authority, effects,
binding and persistence still require their own qualified paths.

## Installed constructor and request owner

- Route the actual selected service startup in `main.rs` and
  `reader_runtime.rs` before ordinary model/device startup. Resolve the trusted
  installed Config path without loading model credentials. Open the existing
  ready format5 Store once. Require configured `reader.selection`, matching
  SharedGroup, current binding, existing registered document admission and the
  existing privately constructed `InstalledReaderSelection` plus supervised
  `ServiceHealth`. Admit the current effective Reader policy before
  constructing an active resident input owner or invoking any native
  activation. Keep the default selected refusing Workflow and its typed
  result for missing or unsupported native admission. Mode, registration,
  closure and policy failures retain their own refusal classification.
- Build an input-only Workflow that combines the same Store's
  `SelectedBackendFacade` with `ResidentSourceOwner`. Reuse
  `RequestInput::wait_released_reader` with the actual Reader corner and
  blank-start disabled. Delegate the released guard to
  `ResidentSourceOwner::begin`, `InstalledFactory` and
  `Session::activate_selected_until`. Keep general device acquisition and
  effects refusing. Do not instantiate the ordinary RealDevice screenshot,
  pen, keyboard or touch writer merely to get its Reader release method.
- Preserve sealed installed profile/artifact, health, quiet-input, service,
  cgroup, activation and recovery checks. Where the installed profile selects
  preactivation, revalidate the original startup policy and mode pins before
  the quiet startup handoff. Reuse that handoff independently of output-backend
  construction. Retain the child and retire its initial connection.
  Preactivation creates no Reader request and consumes no gesture. Startup
  admission grants no authority for the first or any later release. No
  automatic document reopening, replay of the first gesture, stock restoration
  bypass or alternate activation.
- On each genuine release, take its original timestamp and re-admit the current
  effective Reader policy under the matching mode and document custody before
  accepting it as a request or calling the resident owner's begin, activation,
  Observe or CaptureSource. Freeze that request snapshot across capture,
  Prepare, model handoffs and results. Recheck the same pins at the actual
  activation and capture boundaries. A stale, disabled, missing or Joining
  result leaves the request unavailable without new native activation or
  capture, model credential access or fallback. If custody is lost after a
  previously admitted takeover, keep the existing recovery owner. A different
  SharedGroup epoch cannot reuse the old runtime's mode custody.
  Own exactly one iteration and its finalization. Use the resident health
  and input guard throughout capture, derivation, Prepare, delivery and model
  work. Reuse the prepared receiver's
  inner entry so it does not begin a second iteration or replace the released
  input guard. After acquisition the existing owner retires the socket but
  retains the child and request guard. At first model handoff, its delivery
  check retires the acquisition subdeadline only. Failure, including a failure
  after possible takeover, follows the existing finalization and recovery
  owner. A distinct genuine release is required for a subsequent request.
  A lazy takeover that loses the initiating page cannot complete that
  request. The user may reopen the page in the stock UI and release again
  after the retained session is ready.

Ordinary LocalOnly startup, native output and ordinary Ledger behavior remain
on their delivered paths. No new command, data-only shortcut, runtime option
that bypasses admission, or fallback from explicit selected startup.

## Opening an existing selected conversation for a Writer hold

The ordinary lower-right hold is shared by Reader and Writer. A Writer
submission must open and freshly confirm its conversation before its first
provider call, including intent recognition. The installed selected service at
Buddy `0a1c118b` captures the page under the selected document token, but runs
with a refusing output backend. Its historical binding query returns an
association only. The selected native-effect dispatcher and source implementer
are currently test-only. An installed output profile by itself supplies no
selected handoff.

Ordinary output derives its placement and binding receipt from the installed
owner, then writes the binding through the ordinary Ledger. The selected
publication APIs validate and publish a selected closure. There is no installed
operation joining this page effect and binding to the selected closure. The
queued regional Writer starts a new selected draft root and likewise supplies
no adjacent-page ownership.

[Buddy #413](https://github.com/s116821/ReMarkableBuddies/pull/413) implements
the existing-neighbor route for a portrait, best-fit notebook and a selected
binding produced by installed output. It uses the combined service's normal
lower-right release. The current-page Writer path saves a draft in the opened
conversation. Native draft rendering and physical qualification remain open.

The existing-neighbor route works as follows:

1. At the ordinary release, retain the selected token and the original capture,
   including document, page and order. Resolve the immediate successor and its
   exact selected binding and root. Use the existing installed output profile
   and the selected domain effect admission to submit one guarded turn to that
   successor. Recheck the exact selection under the ordered gates and keep them
   through stock input submission. Release the gates before waiting for native
   confirmation. After a fresh observation confirms the expected page and order,
   reacquire the gates and revalidate the original selection. End the original
   release if the selection changed or the handoff or observation is ambiguous.
2. After that verified opening, interpret intent and handwriting together from the
   original capture. Both Reader requests use the bounded prior turns from the
   chosen conversation before appending the new question. Reader validates
   its interpretation before publication and uses it in the guarded answer.
   For a current-page note, retain the request and capture in
   the existing selected conversation. Adapt the existing selected whole-page
   normalizer and preparation to finish that same admitted user turn, then use
   the existing selected Writer generation and publication. The draft remains
   in the selected conversation for later editing and export.

The installed receiver regression uses a registered shared document, a bound
adjacent page and a modeled output owner. It checks exact selection before the
first model handoff, two Reader calls, and one authored Writer request and draft.
The existing normalization admission has no request text. This regression
requires zero model calls when the resulting selection cannot be confirmed or
when a selected publication advances the binding while confirmation is pending.
The latter case must permit the publication without sending a second turn.
The continuation checks that both Reader calls get the exact earlier exchange.
A malformed interpretation ends the request before changing the conversation.
Physical device qualification remains open.

The installed 3.28.0.172 Next operation sends guarded stock input. Use
it while the selected document gate and original release are owned, then
freshly observe the exact target and unchanged document order before the
first provider handoff. If submission or confirmation is lost, end that
request without sending a second turn or calling a provider. A subsequent
release requires a new source observation and admission. There is no
requirement to reconstruct the interrupted navigation. The independent
SelectAdjacent/ReconcileSelection protocol stays disabled in the installed
insertion profile. The existing selected Pending receipt covers later
assistant output and requires a Generated turn, so it does not represent
pre-model navigation.

### First conversation on a shared notebook

For a verified ordinary notebook source, the same installed release can open
its first conversation using `InsertAfter`. When the source already has a next
page, confirm that it has no ambiguous binding and can be identified as an
ordinary page. Return to the exact source before insertion. The full expected
order includes every original page and exactly one new adjacent page.

Admit the original capture, registered document, current selection and absent
source association before the first effect. Reserve the current document and
its admitted catalog and preference selections through the bounded operation
and publication. Competing writes to those selections fail while reserved.
The application holds no Store or domain mutex while waiting for the tablet.
Journal the exact operation with its original conversation and selection link
before sending it.

Require the exact insertion reply and a fresh observation of the new selected
page in the original document with the expected order. Use the installed blank
page evidence when building its binding. Publish the root and binding together
against the admitted selected token before classification. An unknown handoff
or publication stops the release without a model call or another insertion.
A later release may reuse a committed association with fresh adjacent-page
confirmation. If the original insertion was positively acknowledged before
publication failed, verify the same accepted selection, the exact recorded
order with the original source still selected, the original adapter and
profile, and the newly observed blank target. Conditionally publish the same
operation and conversation. An unknown insertion blocks later holds on the
source even when the order has changed. It cannot authorize another insertion
or a provider call.

The first accepted question and its generated reply belong to that selected
conversation. A subsequent admitted hold reuses its binding and prior exchange.
Ambiguous successor ownership, conflicting records and incomplete historical
attempts prevent creation.

On the combined preview's same admitted first opening, the installed Reader
may write the title and formatted question and answer through the existing
target lease. The existing formatter includes About when it fits.
It rechecks the current page and order, installed runtime and blank target
before input. It reserves the admitted selections and publishes the exact
Pending intent for the Generated turn before sending keys. The exact saved
exchange can settle that intent only on the same page and visit, under the
original render session and selected receipt. The installed idle callback can
observe a late save during that session, while the original input witness
remains quiet. A change or uncertain effect retains the pending facts and
never grants permission to retype the answer. The first-output slice fences
another submission on that document while the intent is unresolved. The
[shared Reader follow-up](selected-reader-followup.md) permits a distinct
handwritten question only with one exact local pending output intent and
fresh proof of the already bound adjacent page. The earlier reply remains
unconfirmed in the next request's history.
On the supported RM2 3.29 stock notebook path, use the saved selected source
and its available handwriting under the [page-first opening contract](../open-conversation-before-model/specs/reader-answer-pages/spec.md).
A confirmed existing binding to the right can be reused. The guarded stock
append applies where the source is the last page of a supported portrait
notebook, including a one-page notebook. Ordinary and shared stock Reader
keep the existing Blank capture. For an explicitly assigned registered
stock template, capture the saved ink and compose it with that page's
verified paper after opening the adjacent conversation and before contacting
the model. Other pages' paper is not needed. Unsupported or unreadable paper
must not produce an ink-only substitute. If the newly opened page is still
owned and empty, use the existing short failure reply without recording a
question or image. Keep the stock-assigned template on
the empty successor and apply the existing page and scene ownership checks.
For a source with both pen strokes and stock typed text, capture the same
saved scene and render both layers onto the paper. Use the persisted page
binding to distinguish a Buddy conversation from an ordinary typed page.
Retain the existing short failure behavior if a visible layer cannot be
rendered. The original notebook page remains intact.
Reserve the selected operation before the
first swipe and persist its dispatch claim. A successful stock append preserves
the original page order. Confirm that the intended different stock-assigned
successor immediately to the right is selected before binding it. The runtime
check requires no separate full-notebook comparison, blank-image check, or
extra wait. Publish the selected
root, binding and receipt before classification. A same, wrong, missing or
ambiguous selection ends the request before a provider call. A retained
claim fences another append from the same source until its exact selected
binding has been
reconciled with affirmative deletion. The InsertAfter recovery rules
apply to its own acknowledged native requests.

On a later deliberate handwritten release from the same verified last
page, follow local stock dispatch claims from the first opening. Match each
claim to its exact installed selected binding and verify that its destination
is absent from the live order and explicitly marked deleted in the current
saved notebook table. A missing record, moved or existing page, or a stock
claim without a matching binding fences another append. Key the next claim
by the confirmed deleted predecessor and use the existing blank successor
and selected publication checks. The replacement starts with empty
conversation history. Its predecessor's backend history and facts remain
available under the normal optional context policy.

A binding received from another tablet without the matching local stock
claim remains historical evidence. Even with a saved page tombstone, it
does not establish that this tablet has no unresolved append keyed by a
different predecessor. Shared replacement requires the local claim chain.

Rendering later replies or Writer drafts remains open. The modeled stock
receiver exercises application behavior. The physical RM2 3.29.2.1 trial
remains open for saved source, intended adjacent selection before model
dispatch, and a reply on that conversation page.

[Selected service](https://github.com/s116821/ReMarkableBuddies/blob/0a1c118b9564d41de094372d89789bf19f19cc81/src/workflow/selected_resident_reader.rs) ·
[Installed placement](https://github.com/s116821/ReMarkableBuddies/blob/0a1c118b9564d41de094372d89789bf19f19cc81/src/workflow/resident_source.rs) ·
[Selected binding inspection](https://github.com/s116821/ReMarkableBuddies/blob/0a1c118b9564d41de094372d89789bf19f19cc81/src/conversation/binding_projection.rs) ·
[Selected effect context](https://github.com/s116821/ReMarkableBuddies/blob/0a1c118b9564d41de094372d89789bf19f19cc81/src/conversation/pending/reader_context.rs) ·
[Installed SDK profile](https://github.com/s116821/ReMarkableOpenSDK/blob/c87e5628f35af5647c1d2da3331ad5e07a55f0f8/native/rm2_3_28_0_172/BUILD.md)

## Existing registered document admission

The configured scope is an exact group/key/binding pin, not a wildcard. Verify
the captured document UUID against the catalog owner and
`memory::catalog::document_key(document)`. Recheck Store actor/generation,
SharedGroup epoch and lease, binding, catalog root/mapping, exact receiver-local
registration and current selected token under canonical ordered gates. Hold
mode custody for the request and release it on finalization. Do not hold
domain mutexes during idle input, native socket wait, image derivation or
provider response. Discovery before ordered gates supplies only candidate
pins, which are revalidated inside the gates.

Both closure shapes require the same positive document registration proof.
Reuse the worker's protected accepted root/catalog and validated mapping for
the exact Document owner. A positive offline mapping requires no new network
read. Validate the local catalog projection, registration's exact owner/key
and the local original Initialize operation/hash in accepted lineage. A
missing registration or a received mapping without complete local custody
remains unavailable. For a locally created genesis, verify the agreed
root-and-key genesis base using the existing worker recipe. For a received
genesis, verify receiver-local registration and the accepted descriptor and
applied-base custody in the existing Worker chain. Do not compare a received
Initialize against the local-publication genesis-base recipe or accept a
foreign Initialize as local history. Later accepted activation and local
descendant commits retain their exact current base and token. The verifier is
read-only, bounded and takes the existing selected root/binding authority.
It neither constructs a Binding nor registers a new document.

Reuse the common `Catalog::project` and `Aggregate::project` validation used
by the worker's registration path. The latter already validates the
Conversation/Source/ExportAssociation partition of an exact document with or
without SubjectMemory. Pure conversation readiness must explicitly acquire the
document and matching catalog gates and run this proof. The existing
`with_ready_gate_set` discovery branch alone is insufficient because
`mixed_identity` skips a closure without SubjectMemory. Mixed readiness
additionally validates its complete memory partition and existing catalog
custody. Deduplicate overlapping document, catalog, preference and memory keys
in one ordered set and avoid nested acquisition. Reuse this positive readiness
proof at Prepare, actual submission and new result publication. Do not infer
readiness from selected membership alone, retained history or a configurable
qualification flag.

## Capture, Prepared publication and recovery

1. Under the original released-input acquisition deadline, use the resident
   Observe and CaptureSource exchange. Keep the exact source document/page/order,
   Observe/Capture operation IDs, runtime/activation/boot identity and original
   PNG. Prepare the Source domain schema2 ResidentCapture record using the
   existing historical encoder and validation from `conversation/resident_capture.rs`.
   Preserve the exact original PNG and ordered derived overview and three strips
   with dimensions, crop, DPR, descriptors and byte hashes. This transfer
   retains historical provenance. It supplies neither a current PageObservation
   nor native effect authority. An optional stronger contract for another
   identity sample would need a bounded same-child Observe, with no inference
   about content revision.
2. Freeze a single Prepare operation and its root/user/exchange/evidence/receipt
   identities and original input. Append to an explicitly admitted unbound
   root or create one inside this already registered aggregate. A captured
   page known to be a Buddy output page refuses this source-only route. At
   CAS recheck exact document and selected registration/token, root chronology and heads,
   current selected preference admission, and the original session/input guard.
   Derive media before the domain gates. Atomically call `Store::commit_selected`
   with the exact accepted token, root revision, Prepared Reader User turn,
   ResidentCapture envelope, original and derivative media and the original
   acknowledgment. Validate the candidate closure, preserve unrelated selected
   records/media and retain existing Store/Worker publication behavior.
   An ordinary Ledger root or capture publication cannot precede this CAS.
3. Verify the exact new acknowledgment and selected membership via
   `SelectedDomainProjection` and `SelectedAdmission::capture_images`.
   Reuse the current token and exact root/user/evidence references for
   `run_selected_prepared`. Only a fresh acknowledged Prepare enters the
   existing receiver. Missing, changed, corrupt or omitted media refuses
   without recapture or substitution. Current selected preference and owned
   capture delivery must still pass at the first actual model submission.
4. Freeze separate Interpret and Generate operations using the existing
   selected Reader text publication. A lost Prepare, Interpret or Generate
   acknowledgment can be reconciled only against the exact local original
   transaction, predecessor/input fingerprint, operation, closure and
   acknowledgment. Reuse the selected `Record::Receipt`, Store original
   transaction recovery and bounded lineage. Provide
   historical-only recovery separately from the live admission branch so current
   preference or memory replacement cannot hide the original. Recovery cannot
   produce an active request, replace the active token, rerun a model, recapture
   or permit a fresh operation. Missing proof remains unresolved. Pending
   recovery retains its own existing contract.

## Effective policy and bounded multi-stage handoff

Use the final shared preference API once reconciled. For startup and separately
at each release, capture the trusted raw Config identity and typed base, same
Store generation/mode, exact current preference token or established absence
and admitted document token. Apply the portable declaration overlay in memory,
preserving excluded local settings. Effective Reader enablement gates quiet
startup activation, acceptance of a released request, and request capture.
A shared false overrides a local true, and an admitted shared true overrides a
local false. Effective enablement and selected memory compatibility precede
credential-bearing dotenv loading, `Environment::current`, protected model
credential reads and engine creation. Revalidate only the exact frozen request
pins throughout the request. Keep personalization out of both recognition
requests and apply it through the existing optional enrichment path.

Established selected preferences use the existing offline local proof.
Unresolved first absence stays Joining unless the existing separately
qualified GET-only exception already admits that original read. The exception
retains the sealed Binding gate before any provider credential access, existing
root/catalog checks, original allowance and read-only scope. It neither expands
the eligible provider or command nor supplies a new fallback. It may establish
initial absence before a policy snapshot is accepted. It never refreshes
an admitted snapshot or authorizes native work when the policy remains
unavailable.

Use the existing proposal, independent verification against the exact same
persisted source images, then Interpret, optional memory/personalization
enrichment, and Generate. Under the ordered preference/document/catalog set,
revalidate exact pins at each actual owned model handoff and each new result
publication. For enrichment and Generate join the exact optional selected
memory result and its gates, including an observed empty result when it
determined no enrichment was needed. Preserve the original memory-pin lock
order and consume it only at its proper new publication boundary. Only a
fresh Interpret acknowledgment advances the Reader token. Release gates before
waiting and use bounded cheap progress cancellation, then repeat exact
revalidation before later dispatch and CAS. Unsupported model/provider
ownership refuses. No alternate recognition or model pipeline is required.

Startup admission and optional preactivation use their own bounded startup
window. That window and its snapshot do not carry into a released request.
The proposed 420-second parent deadline starts at the genuine release
timestamp, before policy re-admission. Reserve up to the existing 90-second
acquisition interval for policy and mode checks, any already-qualified
first-absence read, capture, Prepare and first handoff, up to three 90-second
provider windows, and up to 60 seconds total for between-call and final
publication/readback work. Charge initial policy reads to the original
request reservation, with no fresh command or capture allowance after the
check. Clamp subdeadlines to the original parent and preserve tighter native
and qualified first-absence limits.
An unused stage does not permit a fourth call or extend the parent. Reserve
one cumulative object/aggregate/byte allowance and a bounded progress
allowance before admission. Charge discovery, Config and selected reads,
source readback, submission, result verification and exact recovery performed
inside that lifetime. Reserve complete passes at the actual stage boundaries
and size the cheap progress allowance against the complete 420-second window
and actual cadence, including immediate handoff/final checks. Independent
historical inspection has its own bounded read operation with no authority
to resume. No callback may renew allowance, hold a domain lock across a
provider wait or adopt refreshed pins. Reconcile concrete budgets with the
frozen Writer API and the supported Reader payload bounds before coding.

A fresh Generated acknowledgment is a selected draft result. It does not
authorize Pending, native insertion/reuse, rendering or settlement. Preserve
the existing uncertainty fence and original operations. Stale/canceled results
retain only the truthful prior committed state. No ordinary failure publication
or native diagnostic is a substitute.

## Proposed spec deltas for the paired change

### MODIFIED platform-runtime · Explicit selected Reader startup and historical handling

An explicitly configured selected Reader runtime SHALL preserve the refusing
default unless current SharedGroup document readiness, current effective
Reader enablement and the existing installed resident source and health
owners admit the Reader input route. It SHALL establish effective enablement
before quiet startup activation and independently at each genuine release
before request admission, activation or capture. The exact released-request
policy and mode pins SHALL remain fixed through capture, Prepare and all model
and result stages. Absent, stale, Joining or disabled policy SHALL refuse
before new native activation, capture or model credential access. The route
SHALL preserve ordinary LocalOnly routing, existing-only Store custody and
independent historical handling without legacy downgrade.

#### Scenario: Qualified resident input without output

- **WHEN** an installed source and supervised health owner admit a genuine
  Reader release for the exact registered document
- **THEN** the same selected Store receives one bounded historical capture
  and one fresh Prepared acknowledgment through the selected route, without
  ordinary acquisition or native output authority.

#### Scenario: Shared disable overrides the local Reader flag

- **WHEN** saved Reader is enabled and the admitted current shared declaration
  disables it
- **THEN** Reader startup and Reader releases refuse before Reader activation,
  capture, Prepared publication or model credentials.

#### Scenario: Existing shared conversation with only Writer enabled

- **WHEN** current shared settings enable Writer and disable Reader on a qualified installed editor
- **THEN** the editor MAY start for typed notes and revisions in an existing bound conversation under the same document, preference, health and ownership checks
- **AND** reading questions retain their text and receive a disabled notice. Reader input, answering and research remain disabled. A draft alone grants no export.

#### Scenario: Shared enable overrides the local Reader flag

- **WHEN** saved Reader is disabled and the admitted current shared declaration
  enables it
- **THEN** the effective policy allows the existing selected input route to
  proceed through its remaining installed and currentness checks.

#### Scenario: Idle startup authority changes before the first release

- **WHEN** effective Reader or SharedGroup custody changes between idle startup
  and the first genuine release
- **THEN** the release is independently checked against current policy and mode
  custody. An unavailable, stale or disabled request performs no new
  activation or capture and resolves no model credentials. A changed preference
  that remains enabled under the same admitted mode can proceed only with its
  newly admitted pins, frozen within the original release deadline.

Retain the existing unsupported, exact historical recovery, invalid metadata,
idle availability, persisted mode and historical report scenarios.

### ADDED reader-analysis · Installed selected Reader prepares exact historical input

The selected resident Reader SHALL admit both verified registered pure
Conversation and mixed document closures. It SHALL validate the exact captured
document and publish the root, Prepared turn, Source schema2 evidence, all
required media and original receipt in one conditional selected transaction.
Only a fresh exact readback SHALL feed the existing selected Reader receiver.
An uncertain or stale publication SHALL allow only original historical
recovery and SHALL NOT replay the capture, admission or model request.

#### Scenario: Pure and mixed registered custody

- **WHEN** the exact current registered document has either supported closure
  and the resident capture matches it
- **THEN** its complete original and derived media remain linked to the exact
  Prepared turn and any unrelated document memory remains unchanged.
- **AND** a missing, stale, foreign or unreceived registration refuses without
  ordinary publication, registration or a model call.

### MODIFIED reader-analysis · Selected request and draft publication

Selected interpretation and Generated publication SHALL retain the original
effective preference and canonical selected custody through every actual
submission and result publication, joining optional selected memory as
applicable. It SHALL use one cumulative bounded request across the distinct
analysis, verification and optional enrichment stages and preserve exact
original-only recovery independently of fresh admission. A selected Generated
draft alone SHALL grant no output authority. A first Reader exchange may use
the independently admitted and verified first-page output described above.

#### Scenario: Original request remains valid across multiple bounded calls

- **WHEN** the unchanged request takes more than a one-stage allowance while
  remaining within the original selected Reader deadline and reservations
- **THEN** the existing model stages may complete using the original pins,
  and exactly one selected Generated result publishes without a new budget,
  fallback, or device effect.

Retain the existing lost acknowledgment and preference drift cases. The
active shared preference and selected Worker requirements apply throughout.

## Implementation and verification tasks

- [ ] Root independently reviews this leaf, reconciles the current Writer
  preference/LLM/memory API and confirms the exact paired source bases before
  work starts.
- [ ] Reader lane implements startup, input-only Workflow, single iteration
  and finalization in `src/main.rs`, `src/reader_runtime.rs`,
  `src/workflow/{mod,orchestrator,resident_source,selected_backend}.rs` and
  the narrow input receiver. Keep ordinary and unqualified CLI controls.
- [ ] Factor historical capture construction in
  `src/conversation/resident_capture.rs`. Add selected Prepare and exact
  receipt verification alongside selected Reader publication. Coordinate
  the worker catalog/readiness hook with the owner of the shared modules.
  Avoid changing Writer, Manager, ordinary output or REM-26 recognition.
- [ ] Wire the reviewed effective consumer through
  `src/workflow/reader_attempt{.rs,/selected.rs}`,
  `src/conversation/selected_reader_write.rs` and the existing owned
  submission and memory interfaces after their API freezes.
- [ ] Exercise the actual constructor/refusal in `tests/reader_runtime_cli.rs`
  and the existing owned Linux resident peer for release → capture → selected
  CAS → readback. Cover pure and mixed registration, received versus
  locally created genesis, same-child second request, stale mode/head/catalog,
  foreign document, cancellation, missing/corrupt media, lost acknowledgment
  and no ordinary record, extra operation or effect command.
- [ ] Exercise both overlay directions at startup and release. Change
  preference and mode independently between startup and first release, and
  mutate the admitted pins before capture. Assert disabled/stale cases make no
  new activation, Observe/CaptureSource, Prepare or credential call. Verify
  policy admission uses time and reads from the original release reservation.
- [ ] Extend selected Reader persistence and composed-memory fixtures with
  guarded localhost model calls. Assert same source bytes in both recognition
  requests, independent verification payload, optional enrichment only after
  Interpret, a healthy delay across both former command/pulse limits and the
  one-stage lifetime, cumulative budget refusal, and mutations before each
  submission, during waits and immediately before CAS. Verify original-only
  recovery after drift and a truthful Generated acknowledgment.
- [ ] Main owns later evidence for the approved installed profile, genuine
  release and exact open-page capture after supervised activation, retained
  child, cancellation and independent stock recovery on RM2. Root owns
  source review, paired CI and eventual delivery. Production shared-provider
  Binding, provider qualification and broader Reader/native output remain
  separate gates. Do not archive the active change on precode or source-only
  evidence.
