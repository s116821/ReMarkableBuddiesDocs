# reader-answer-pages

## Purpose

Describe the implemented reader answer pages contracts, initially baselined from v0.1.4. Known gaps are explicit and require a later change delta to alter.

The v0.79.9 Reader waited for transcription agreement before choosing an answer page. The [installed handwritten submission change](https://github.com/s116821/ReMarkableBuddiesDocs/pull/214) moves that choice to immediately after source capture, before the first provider request.

## Requirements

### Requirement: Successor navigation and identity heuristic

The automatic native acquisition path SHALL first resolve current Buddy-page reuse using the stored conversation binding and current page identity. A relevant current Buddy page SHALL be reused without a successor navigation attempt. Otherwise the path SHALL retain the ORIGINAL source identity/order, resolve its immediate successor, reuse a qualified relevant Buddy successor, or insert after that original source and before a positively identified non-Buddy successor after fresh placement revalidation. A verified end of document SHALL allow qualified creation after the original source once current-page reuse is ruled out. Unknown recognition/association SHALL not authorize creation. Verified RM2 navigation SHALL use ordered native identity and fresh settled pixels under the reader-responsiveness contract.

When the standalone prepared-page workflow is selected on a supported portrait layout, it SHALL compare the source and destination views to check whether its single forward swipe moved. Masked screenshot similarity of at least 0.999 means the view stayed on the same page. Unsupported layouts SHALL refuse before a swipe. This navigation check establishes movement only. Neither failure nor refusal SHALL draw source feedback.

#### Scenario: Automatic end of document
- **WHEN** qualified current-page assessment rules out reuse and verified native order has no successor after the original source
- **THEN** the automatic path may create after that source under the native creation/identity/preservation gates; a callback alone does not establish a usable target

#### Scenario: Standalone navigation has no successor
- **WHEN** the standalone prepared-page workflow has no known successor or its next-page attempt leaves the screenshot sufficiently similar to the source
- **THEN** no answer is written and a non-ink NoSuccessor diagnostic is recorded without creating a page or swiping backward

#### Scenario: Physical gesture and completion
- **WHEN** navigation requires a swipe
- **THEN** the ordinary gesture uses 15 steps at 10 ms intervals after 50 ms of initial contact. Verified-layout completion uses correlated state. Unsupported ordinary layouts refuse before dispatch.

#### Scenario: Capture allocation changes after the swipe
- **WHEN** a destination observation within verified RM2 navigation detects changed mappings or a discovery candidate disappears from the fresh map after an I/O error
- **THEN** navigation SHALL discard the incomplete observation and any partial destination pair
- **AND** it SHALL require two fresh matching observations under the original deadline, retained input guard and native document, order and visit checks
- **AND** it SHALL issue no second swipe and SHALL preserve the existing refusal behavior for other capture errors

### Requirement: Blank and existing answer page classification

Buddy SHALL recognize an existing conversation from its stored notebook and page binding and verified current page identity. Heading text, appearance and cached screenshots SHALL provide no ownership. The standalone prepared-page workflow SHALL leave an occupied unbound successor intact and return without issuing a model request for that submission.

#### Scenario: An old answer or handwritten heading on an unbound page
- **WHEN** the successor contains user content or a heading copied from Buddy but has no qualified binding
- **THEN** Buddy neither adopts that page nor appends an answer there.

#### Scenario: Explicit prepared blank output
- **WHEN** the standalone workflow confirms a distinct successor with a blank screen, an empty saved scene (or a page awaiting its first save), and backing metadata identifying a Blank notebook page or an inserted PDF note
- **THEN** it may present its first answer without reading or saving a header image.

#### Scenario: Returning to a scrolled conversation
- **WHEN** the current page or immediate successor has the qualified binding for the conversation
- **THEN** Buddy can reuse it while the heading is off-screen.

### Requirement: Header and Q&A rendering
On a verified blank standalone successor the system SHALL select body style, type the display heading and spacing, and render the answer without waiting for or recording a heading image. It SHALL enclose each new block in `<Start of Q-A block for Q @ (x, y)>` and `<End of Q-A block for Q @ (x, y)>`, using identical normalized selected-content coordinates formatted to at most two decimal places without redundant trailing zeroes. Between the delimiters the system SHALL type the Q: question, two newlines and the A: answer. A newline SHALL precede and follow the closing delimiter. New blocks SHALL omit the former --- footer.

#### Scenario: Complete output boundary
- **WHEN** Q&A typing completes successfully
- **THEN** the exact composed block, including both delimiters and its final newline, is eligible for the shared undo/redo session, while a partial typing failure creates no usable history.

#### Scenario: Highlight and outline coordinates
- **WHEN** a highlighted or outlined selection has normalized center (0.5, 0.5)
- **THEN** both boundary lines contain Q @ (0.5, 0.5), while the question inside begins with ordinary Q:.

#### Scenario: Historical answers
- **WHEN** an existing page contains plain-Q/--- or Q-@/--- answers
- **THEN** the standalone path leaves the occupied page intact. A qualified binding on the installed path can reuse its recorded display format.

### Requirement: Unified title and plain Reader text on new installed pages

Under the signed installed output profile, Buddy SHALL write the shared `ReMarkableBuddies` heading when it creates a conversation page. On a page created under this display procedure, Reader SHALL render the exact interpreted question before the exact answer with `Q:` and `A:` labels, without application-generated QA delimiters or selection coordinates. The existing guarded target renderer SHALL retain the page's display procedure in its existing binding for reuse. Display choice SHALL NOT confer page association or current write permission. Provenance, role content and turn identities in the ledger SHALL be preserved.

#### Scenario: First Reader answer on a new installed conversation page

- **WHEN** the guarded signed installed renderer writes a verified question and answer to a newly inserted Buddy page
- **THEN** it submits the unified heading followed by the exact question and answer without application-generated QA delimiters or coordinates.

#### Scenario: Blank start

- **WHEN** the guarded signed installed path creates a blank conversation page
- **THEN** it submits only the unified heading and spacing, with no fabricated turn or model request. Reopening an already bound page writes nothing.

#### Scenario: A conversation page is reused

- **WHEN** current qualification identifies a previously bound Buddy page
- **THEN** the renderer uses the display procedure recorded for that page and omits the creation heading. Previously bound legacy output, manual output and frozen fixture output retain the existing QA format. A heading or other user text SHALL NOT establish page ownership.

### Requirement: Invalid successor recovery
In the automatic path, a positively identified non-Buddy successor SHALL be preserved and may permit qualified insertion between the ORIGINAL source and that neighbor after current source/session/order revalidation. An unknown/uncertain successor or recognized Buddy candidate with unresolved association SHALL grant no insertion permission. If restoring the original displayed source is required, recovery SHALL check source identity before navigation, attempt at most one previous-page swipe and verify once; any failure SHALL stop without retry or relocating the insertion anchor.

In the explicitly selected legacy/manual fallback, an Invalid successor SHALL retain the existing source precheck and bounded return behavior: if already on the saved source at similarity0.999, do not navigate; otherwise attempt at most one previous-page swipe and verify once, with no retry after failed verification or input/capture error. The caller SHALL record a non-ink typed failure after recovery or recovery failure, with no source-page display mutation. Legacy Invalid classification alone SHALL not authorize automatic insertion. Source: src/workflow/navigation.rs and the planned automatic acquisition contract.

#### Scenario: Automatic inspection finds an ordinary neighbor
- **WHEN** the inspected successor is positively non-Buddy and original source/session/order remain qualified immediately before publication
- **THEN** the automatic path may insert before that preserved neighbor under the native contract instead of treating it solely as a legacy InvalidSuccessor failure

#### Scenario: First return fails
- **WHEN** the single previous-page swipe does not restore source similarity
- **THEN** recovery reports Unconfirmed and the caller records Device without another swipe or insertion

#### Scenario: Already on the source
- **WHEN** recovery's initial check matches the saved source, including a forward attempt that did not leave it
- **THEN** recovery reports AlreadySource with no previous-page swipe
- **AND** the legacy forward no-movement guard records NoSuccessor without invoking reverse recovery at end of document

#### Scenario: Successful return
- **WHEN** the source is initially absent and the single previous-page swipe restores it
- **THEN** recovery reports Returned after one precheck, one swipe and one postcheck; an automatic insertion still requires its separate qualified acquisition and placement checks

#### Scenario: Navigation or capture error
- **WHEN** a source-identity check or the previous-page operation returns an error
- **THEN** recovery propagates that error and performs no further navigation or insertion; the render-error handler records Device without feedback input

### Requirement: Failure display and loop errors
Reader SHALL retain distinct Selection, Transcription, Provider, NoSuccessor, InvalidSuccessor and Device failure classifications without drawing, erasing, selecting tools or typing errors on source pages. The diagnostic SHALL be recorded at most once per iteration; it is not visible Buddy-page feedback. Provider/device errors in single-iteration mode SHALL propagate; loop mode SHALL log recoverable errors without arbitrary Error text and terminate on latched input/cancellation failure. REM40 supplies later sanitized conversation error turns.

#### Scenario: Proposal transport error
- **WHEN** a proposal request fails
- **THEN** Provider is recorded without ink and the original error propagates; loop mode writes no error text.

#### Scenario: Selection or transcription refusal
- **WHEN** analysis declines or independent transcription disagrees
- **THEN** Reader records the diagnostic and leaves the source ink untouched. A refusal does not trigger another navigation or publish a proposed answer.

#### Scenario: Six distinct causes
- **WHEN** selection, transcription, provider, no-motion, invalid-successor or device failures occur
- **THEN** logs/simulator diagnostics retain distinct classifications without any persistent X or segment.

#### Scenario: Unconfirmed recovery or input loss
- **WHEN** recovery is unconfirmed or guarded input is cancelled
- **THEN** no additional swipe or feedback input occurs; latched input failure prevents another iteration.

#### Scenario: Existing handwriting
- **WHEN** the former status corner contains user ink
- **THEN** it remains untouched on success and failure, with no new feedback eligibility requirement.

### Requirement: Reusable page decisions and Q&A composition
The workflow SHALL expose reusable source-page verification and pure answer-page classification/Q&A composition helpers, preserving existing thresholds, masks, formatting and verified completion semantics. Recovery SHALL use the single-attempt policy in Invalid successor recovery. Source: src/workflow/mod.rs, src/workflow/navigation.rs and src/workflow/orchestrator.rs.

#### Scenario: Equivalent navigation comparison
- **WHEN** forward movement or return-to-source is verified
- **THEN** both use the same masked source-page identity helper at threshold 0.999.

#### Scenario: Regression coverage
- **WHEN** rendering and classification regression tests run without device access
- **THEN** they cover blank and occupied pages, including old or copied headings, UI-mask changes, different image sizes and exact Q&A separators/line breaks.

### Requirement: Resident historical source capture
Buddy SHALL route source capture through the existing resident request, input,
health and runtime checks under resident-capture-integration.md. It SHALL retain
the original deadline and expected source, accept only SDK-validated historical
image evidence and grant no page observation or write authority from that result.
Capture SHALL neither journal a mutation nor resolve a prior uncertain effect.
Original v1/v2 mutation frames and digests SHALL remain unchanged when live
transport advances to revision 3; mutation-journal bounds SHALL remain unchanged.

#### Scenario: Capture exceeds an ordinary control frame
- **WHEN** an admitted source capture returns a valid bounded image larger than 64 KiB
- **THEN** the consumer delivers historical image evidence only after final input, health and runtime admission

#### Scenario: Capture is canceled while awaiting pixels
- **WHEN** input cancels or the original deadline expires during capture
- **THEN** the request retires without image delivery or automatic retry, preserves the resident child and retains prior uncertain effects

#### Scenario: Capture source or image is inconsistent
- **WHEN** a correlated response changes the expected source or has invalid image bytes
- **THEN** the consumer reports integrity failure and withholds the capture

### Requirement: Resident caller progress
Buddy SHALL service caller cancellation and main-thread health during resident
socket startup and request waits using the original deadline. Progress failure
SHALL preserve original pending-effect uncertainty and Store reservations;
only explicit predispatch proof SHALL permit known-not-dispatched recording.
Startup failure after spawn SHALL retain evidence and stop only the owned child.
For an established session, ordinary request cancellation, timeout or idle
connection retirement SHALL preserve the resident process. Reconnection SHALL
retain its verified activation, use fresh connection identities, preserve
original uncertainty and never replay an effect. Health or session integrity
failure SHALL still enter independent recovery.
Installed Session operations SHALL obtain input progress from an owned Linux
observer guard. Cancellation SHALL remain sticky for that request, while later
observer errors SHALL still be treated as integrity loss. Postactivation input
descriptor renewal SHALL overlap old and new observation without reusing a stale
page/process guard or resetting cancellation.

#### Scenario: Cancel while the resident endpoint is starting
- **WHEN** installed progress fails before socket readiness or handshake completion
- **THEN** startup fails under the unchanged deadline, the owned child is stopped and reaped, and retained evidence does not claim native cancellation or recovery

#### Scenario: Cancel an already dispatched effect
- **WHEN** input or health progress fails while awaiting insertion or selection
- **THEN** the original attempt remains uncertain across Store restart and no retry is inferred from the closed connection

#### Scenario: Idle connection closes between conversations
- **WHEN** the endpoint retires an idle connection while the verified resident process remains healthy
- **THEN** the next admitted connection uses fresh identities with the same resident process and retained evidence, without restarting stock or replaying a prior request

#### Scenario: Input changes during an authority check
- **WHEN** a request's service or runtime authority check takes time and input cancels during that check
- **THEN** fresh input admission refuses the request before effect reservation or dispatch

#### Scenario: Request expires during outcome publication
- **WHEN** cancellation, the original deadline, or input-observer failure occurs while a valid reply is being durably recorded
- **THEN** final admission refuses reply delivery, preserves the actual recorded historical outcome without replay, and treats observer failure as a session integrity failure

#### Scenario: Caller deadline differs from failed service observation
- **WHEN** a bounded service read fails during request progress
- **THEN** only an explicitly typed caller deadline with successful owned-command cleanup may retire the request ordinarily; internal read timeout, integrity failure, or an unreaped command remains fatal

#### Scenario: Input quiets after canceling a request
- **WHEN** an owned observer reports activity or an unfinished contact and later reports quiet input
- **THEN** the same request remains canceled, and a subsequent observer error still becomes integrity loss

#### Scenario: A verified answer is canceled before its first possible native effect

- **WHEN** input cancels a generated Reader answer during read-only target admission
- **THEN** Buddy records the assistant turn as canceled and does not navigate, bind, insert or write
- **AND** a distinct later release may reconnect to the same healthy Reader

Before the first possible navigation, binding, insertion or output, Buddy
SHALL durably record pending output. Cancellation after that boundary SHALL
retain uncertainty unless an independent observation settles the effect.

#### Scenario: Input changes while descriptors are renewed after activation
- **WHEN** fresh input descriptors are constructed before retiring the old observer
- **THEN** old and new observations both participate in final admission, activity on either refuses continuation, and any renewal failure invalidates the guard without retry

### Requirement: Durable resident insertion attempt reservation
The resident SDK consumer SHALL durably reserve the exact original insertion frame/digest and conversation before request bytes, using the existing Store ownership/serialization boundary. A reservation SHALL reject reused operations and replacement attempts for unresolved or observed conversations, survive restart and generation changes, and retain uncertain outcomes for read-only reconciliation of the original target. Only a durably recorded known-no-effect outcome SHALL permit a new caller-selected operation; no automatic retry is supplied. Historical replies SHALL NOT grant binding, rendering or native persistence authority. Malformed or incomplete journal state SHALL refuse without resetting it. Detailed consumer obligations are in resident-client-integration.md.

#### Scenario: Response is lost after request admission
- **WHEN** an insertion loses its authenticated connection after pending admission
- **THEN** the original conversation/operation/source/target reservation remains, and neither reconnect nor a fresh operation/target can automatically authorize another insertion for that conversation

#### Scenario: Journal cannot be made durable
- **WHEN** reservation persistence or validation fails before request admission
- **THEN** no insertion bytes are sent, existing evidence is preserved, and any uncertain publication remains conservatively reserved

#### Scenario: Historical insertion response is stored
- **WHEN** the SDK returns an attributed insertion observation and the consumer records it
- **THEN** it remains historical correspondence without native persistence, current selection, qualified page binding or render authority

#### Scenario: SDK protocol upgrades with retained attempts
- **WHEN** the consumer moves from v1 to v2 with prior insertion attempts
- **THEN** original canonical frame/digest fields, consumed operations and unresolved reservations survive unchanged; responses require the original digest and matching revision, and live requests use v3 without replaying historical effects

### Requirement: Durable resident target-selection attempts
Selection SHALL reserve its exact original effect frame/digest before pending
admission or bytes, using the same Store-owned bounded journal and consumed-operation
namespace as insertion. Unknown outcomes SHALL block later effects for that
conversation. Observed insertion/selection SHALL allow only fresh selection of the
same document/target, not another insertion or different-target fallback. A known
refusal SHALL NOT erase an earlier target restriction. Historical selection SHALL
remain separate from binding, capture, writing and native settlement authority.
Detailed transition and schema obligations are in resident-selection-integration.md.

#### Scenario: Selection response is lost
- **WHEN** a selection request loses its response after admission
- **THEN** its original operation/source/target remains reserved, later insertion and selection refuse, and only typed read-only reconciliation is available without clearing the reservation

#### Scenario: Created or reused Buddy needs selection
- **WHEN** an earlier insertion or selection was observed for a conversation
- **THEN** a new operation may select only that same document/target under fresh expected facts; a refusal of that new selection does not remove the earlier restriction

#### Scenario: Selection journal is upgraded
- **WHEN** a successful write upgrades the legacy insertion-only journal to format 2
- **THEN** original frame/digest/outcome fields and consumed operation IDs are retained, and readers that do not support the new format refuse it

#### Scenario: Outcome publication reports failure after storing a valid reply
- **WHEN** a publication error is reported and the journal is later reopened
- **THEN** the actual validated stored outcome governs fresh-operation admission: an observed result restricts selection to its original document/target, Reserved or Indeterminate blocks both effects, and every later effect requires a successful synchronized whole-journal reservation write before bytes; the original operation is never replayed

### Requirement: Stored association input remains historical in SDK acquisition decisions
The existing SDK acquisition decision seam SHALL consume the real historical Ledger through a read-only lookup under historical-binding-projection-contract.md. A saved match SHALL map only to historical evidence, and missing/failed/conflicted/tombstoned stored data SHALL remain unresolved rather than the model's affirmative Missing or RelevantModelAssociation input. Existing complete Synthetic observation/receipt guards SHALL precede lookup. This increment SHALL leave installed Reader behavior unchanged and grant no reuse, insertion, adoption, binding or rendering permission.

#### Scenario: Matching saved association is supplied to current-first assessment
- **WHEN** the guarded SDK decision consults a matching historical Ledger association
- **THEN** it remains unresolved as a current-effect decision, without unnecessary successor inspection, Store writes or SDK effects

#### Scenario: Positive recognition accompanies uncertain stored data
- **WHEN** positive ordinary or non-Buddy model recognition accompanies missing, failed, conflicted or tombstoned stored inspection
- **THEN** it cannot erase that uncertainty to produce a reuse candidate or insertion plan through this lookup

### Requirement: Buddy-page recognition and reuse precede automatic insertion
The automatic product workflow SHALL identify and reuse the relevant current Buddy page or its relevant immediate successor before creating another page. It SHALL reuse the existing REM-37 document/page-to-conversation Store binding with current native identity/order and device qualification, not invent a separate registry. The stored page binding and current document, page and placement SHALL establish existing conversation ownership. A missing, stale, conflicting or imported-only binding SHALL NOT authorize adoption, writing or insertion. Separate positive evidence of an ordinary source or neighbor may allow guarded insertion. Lower-level SDK insertion tests SHALL NOT establish this product requirement.

#### Scenario: Current or adjacent Buddy page is already relevant
- **WHEN** a qualified binding and current page identity establish the relevant Buddy page is current or immediately follows the original source
- **THEN** the workflow reuses that page and creates no duplicate; a verified current-page binding avoids unnecessary successor inspection

#### Scenario: Association is unknown or stale
- **WHEN** a binding is missing, conflicted, stale or inconsistent with current native identity/order, or a legacy candidate is unbound
- **THEN** the workflow preserves the page. It may insert only with independently verified ordinary placement or a qualified end of document

#### Scenario: Guarded checks confirm an ordinary successor
- **WHEN** current page identity, placement and saved-content checks positively identify an ordinary successor
- **THEN** after fresh source/session/order revalidation the workflow inserts between the ORIGINAL source and that same neighbor, preserving both and all saved ink regardless of the displayed inspection page

#### Scenario: Placement changes during inspection
- **WHEN** the original source, immediate neighbor, document/session or ordered inventory changes before insertion publication
- **THEN** the planned insertion refuses without relocating its anchor, creating a duplicate or replaying an effect

#### Scenario: Recognized Buddy candidate has an unresolved association
- **WHEN** recognition identifies a Buddy candidate but its relevance or existing conversation association is conflicting or unresolved
- **THEN** the page remains untouched until the existing relevant binding and current placement are verified. An apparent heading alone grants no permission

### Requirement: Local SDK acquisition planning preserves reuse and original placement without effect authority
The experimental local consumer SHALL assess a relevant current Buddy candidate before successor inspection, consume supplied read-only association projections and observation-bound recognition, and retain missing/stale/imported/conflicting ownership as unresolved evidence rather than permission to duplicate a page. It SHALL preserve the ORIGINAL source and exact order through an SDK-created successor navigation receipt, with complete opaque current/receipt observation equality. Only positive ordinary source and confirmed non-Buddy successor, or exact synthetic end, SHALL yield an explicitly synthetic placement plan after the original source. This seam SHALL allocate no target, dispatch no SDK creation/navigation, mutate no Store/binding, construct no NativeCommitted or renderer permission, and grant no installed Reader permission from a synthetic decision.

#### Scenario: Relevant current association is supplied
- **WHEN** the complete fresh synthetic current observation and exact page/conversation association agree
- **THEN** the model returns a reuse candidate with only current lookup and no successor inspection or creation

#### Scenario: Association or recognition remains uncertain
- **WHEN** binding is missing/historical/conflicted or recognition is blank, unavailable, unknown or mismatched
- **THEN** no insertion plan is produced from that uncertainty, and an unbound Buddy candidate stays unresolved

#### Scenario: Confirmed ordinary successor is displayed after inspection
- **WHEN** SDK successor evidence matches the original source, exact immediate neighbor/order and fresh completed observation, and positive non-Buddy recognition has no contradictory claim
- **THEN** the model retains an after-original/before-neighbor plan without retargeting creation to the inspected successor or dispatching the stale original source guard

### Requirement: Synthetic return matching does not refresh logical claims or effect authority
The local placement model SHALL retain either uninspected end or the actual validated successor completion. Its pure continuity matcher SHALL require explicit Synthetic origins, exact original order/adjacency and SDK-created Previous receipt source matching that retained completion, target matching original source and supplied source matching returned completion. End plans SHALL require no receipt and unchanged full original observation still at end. Results SHALL remain point-in-time SyntheticSourceContinuity under buddy-source-continuity-contract.md, not proof of collection freshness, logical association/recognition refresh, native qualification or creation/render/binding permission. No effects, allocation, SDK private-field reconstruction or CreationRequest conversion SHALL be added.

#### Scenario: Supported synthetic return preserves the original anchor
- **WHEN** the Previous receipt closes from the retained inspected successor to the exact original page/order and the supplied completed observation agrees
- **THEN** the matcher returns source continuity while retaining historical original placement and conveying no effect permission

#### Scenario: Return or end evidence is wrong or stale
- **WHEN** receipt is missing/unexpected/foreign, direction or target differs, order/adjacency changes, or opaque completion/current evidence disagrees
- **THEN** matching refuses without navigation, creation, target allocation or fallback to a stale original source

#### Scenario: Logical claims change independently of SDK state
- **WHEN** Store-like association or recognition changes while supplied SDK continuity remains equal
- **THEN** a continuity result does not validate those claims or authorize an insertion, and future effectful use still requires separate current logical and SDK guards

### Requirement: Owned resident runtime startup
The Linux resident runtime owner SHALL verify supplied approved artifact bytes, publish one fresh synchronized SDK admission, retain its directly launched reader, required vendor companion and authenticated connection, and preserve diagnostics under resident-runtime-integration.md and resident-vendor-companion.md. It SHALL use one absolute startup deadline and at most one handshake, close and stop only its owned processes on failure/shutdown, retain effect uncertainty, and make no native capability claim from protocol readiness. Both original vendor services SHALL be terminal with their groups drained before replacement launch. The companion SHALL retain its exact executable, process and broker-owner identity; loss SHALL fail the session without restart or effect replay. Stock-service handoff, lazy activation, health/recovery and installed Reader qualification SHALL remain required before production use.

#### Scenario: Vendor companion cannot start or loses ownership
- **WHEN** the required companion cannot start, exits, changes identity or no longer owns its admitted system-bus name
- **THEN** the runtime withholds request delivery, preserves unresolved effects and attempts bounded cleanup of every owned child before independent recovery

#### Scenario: Companion name acquisition follows service activation
- **WHEN** dependency-driven recovery observes the companion active before its bus name exists
- **THEN** it retains that exact process incarnation and waits within the original deadline for the matching owner
- **AND** replacement, malformed ownership, failed admission or deadline expiry withholds Buddy and completion without a separate companion start

#### Scenario: Controller fails while the vendor pair is stopping
- **WHEN** independent recovery observes stock terminal but the original companion group is still populated
- **THEN** it waits within the original recovery deadline and submits no stock start until both original services and groups have terminal proof
- **AND** an already-active verified stock service is observed without a new start or a demand that its restored companion be stopped

#### Scenario: Disposable companion selection is versioned
- **WHEN** a native disposable candidate explicitly selects the companion contract
- **THEN** candidate version 3 and ownership version 2 bind the same original companion baseline, and the observer obtains its runtime selection from those pinned candidate bytes
- **AND** old candidates and fixture candidates cannot silently select the companion contract or reuse spent execution state

#### Scenario: Stock restoration includes its companion
- **WHEN** independent recovery restores the original stock service graph
- **THEN** it verifies the restored stock and companion incarnations and original policies before restoring Buddy or reporting completion, without replaying the failed activation

#### Scenario: Companion shutdown consumes its grace or fails signalling
- **WHEN** the explicit two-process runtime stops and its companion does not exit cooperatively or a signal fails
- **THEN** fixed TERM/KILL/reaping phases retain the original cleanup deadline, reader termination still occurs, and each retained child has separate signal-error and observed-exit evidence
- **AND** an exhausted deadline still permits required forced dispatch, but never proves reaping, graceful vendor persistence or independent stock recovery

#### Scenario: Owned endpoint becomes ready
- **WHEN** the exact reader child consumes the original admission and completes its single authenticated handshake, and the owned companion passes its process/executable/broker-owner admission within the same startup deadline
- **THEN** the owner retains both children, their process incarnations and artifact pins, directory and connection together; readiness establishes only the admitted runtime connection and grants no page-writing authority

#### Scenario: Startup fails or runtime closes
- **WHEN** artifacts/admission/process identity fail, either child exits or loses its admitted ownership, the deadline expires, or the caller shuts down the owner
- **THEN** the connection closes and bounded termination is attempted for both owned children even if one cleanup fails; separate reaping/error evidence, original uncertainty and admission/diagnostic files remain, and no launch, handshake or native effect is automatically retried

### Requirement: Independent bounded stock restoration
Installed native activation and recovery SHALL share one fixed boot-scoped occupied lease path. A versioned lease SHALL bind a distinct release-approved recovery-profile digest as well as the native profile and adapter identities. The recovery helper SHALL verify its own actual PID1 oneshot process, invocation, executable and populated service group, the unchanged protected installation/profile, and the original terminal Buddy service/group before restoring stock under resident-supervisor-integration.md. Missing, malformed, duplicate, stale or changed evidence SHALL refuse without resetting the activation lease. An unqualified profile SHALL NOT be synthesized from live observations or shipped as approved configuration.

Restoration SHALL issue at most one fixed nonblocking stock start with job-mode=fail per helper attempt, only after zero stock process fields, no job and actual group emptiness are bracketed with unchanged service state, and the owned reader/companion group has drained. Already active or starting stock SHALL be observed without a new command. Unknown command outcome SHALL retain possible queued-job effects without automatic retry. Success SHALL require stable actual stock and vendor companion process incarnations, executable bytes/argv, group membership/population, original loaded policies and no pending jobs, followed by renewed original Buddy/helper/lease admission within the original deadline. The companion's original dependency graph SHALL supply restoration; recovery SHALL NOT independently start its original service while stock is inactive. Recovery SHALL NOT kill/restart stock or imply visual readiness or document persistence.

#### Scenario: Conflicting shutdown job arrives
- **WHEN** a conflicting PID1 stop job arrives after the pre-start sample
- **THEN** job-mode=fail refuses replacement, the helper retains the consumed lease and reports failure or uncertainty without a second command

#### Scenario: Installed Buddy recovery trigger can replace pending jobs
- **WHEN** approved or loaded Buddy OnSuccessJobMode or OnFailureJobMode is absent, duplicated or differs from fail
- **THEN** installed admission refuses before stock stop or native launch; trigger targets alone do not grant recovery eligibility
- **AND** unchanged vendor stock modes remain pinned without unit rewriting, and matching Buddy trigger modes alone do not qualify system shutdown behavior

#### Scenario: Recovery starts during original stock shutdown
- **WHEN** an approved stock service is deactivating in a known stop/final substate with the lease's original invocation and last-main PID
- **THEN** recovery waits within its original 120-second deadline, retaining the nonzero systemd start timestamp, and may issue its first start only after that identity is retained or completely cleared in inactive/dead, no process/job remains and the stock group is empty

#### Scenario: Startup uncertainty precedes shutdown
- **WHEN** the helper has already requested a start or observed startup or an unknown pending job before a later shutdown/terminal sample
- **THEN** it never resets the no-retry restriction or issues another start, and partial/changed shutdown identity or deadline expiry also refuses

#### Scenario: Recovery timeout policy differs
- **WHEN** loaded or approved helper TimeoutStartUSec, Buddy WatchdogUSec or stock TimeoutStopUSec differs from the supported 130-second, 120-second and 90-second values
- **THEN** installed admission refuses; matching these values alone does not qualify actual shutdown/startup timing

#### Scenario: Exclusive recovery command on a boot without a recorded activation
- **WHEN** the exclusive recovery command observes only the final activation record absent beneath the unchanged existing protected fixed directory
- **THEN** it returns NoRecordedActivation without configuration, Store, provider, device or service startup, without changing the directory or claiming stock readiness
- **AND** missing parents, any occupied invalid record, symlinks or observation errors remain failures; no outcome resets the activation latch

#### Scenario: Recovery command mixed with ordinary application options
- **WHEN** recovery is requested with another application or maintenance option
- **THEN** argument validation rejects the combination before either operation runs; recovery accepts no arbitrary unit or path override

#### Scenario: Recovery is invoked again after an uncertain start
- **WHEN** the original immutable lease remains valid and stock is already active or starting
- **THEN** the helper verifies or observes stock without another start, and reports success only after the complete stable process/service checks

#### Scenario: Installation or process changes during restoration
- **WHEN** the bound profile, loaded policy, artifact, original Buddy terminal evidence, helper context, or restored stock identity changes
- **THEN** restoration does not report success and neither resets the activation latch nor repeats a native effect

### Requirement: Installed resident session owns stock handoff
The installed caller SHALL compose the protected recovery installation, fixed boot lease, actual Buddy/helper/stock service contexts and resident runtime under resident-supervisor-integration.md and resident-vendor-companion.md. The two-process profile SHALL explicitly retain and admit the original vendor companion service/process/group and its fixed artifact/policy identities; an old profile SHALL NOT silently opt in. It SHALL arm fatal main-thread health ownership before exclusive lease publication can leave occupied state, issue at most one fixed nonblocking stock stop with job-mode=fail, and launch only after stable termination of both original services and recursive group emptiness or qualified deletion. The entire activation SHALL use one at-most-60-second deadline. The session SHALL retain its lease, artifact pins and both children, verify child membership before exposing its connection, and permanently fail the actual ordinary runtime on any post-publication failure or session drop. Neither publication, service health, handshake nor caller callback success SHALL establish current page identity or native mutation authority. Product admission and fresh source/cancellation reacquisition remain required.

#### Scenario: Lease publication fails after creating occupied state
- **WHEN** exclusive publication or its closing checks fail without returning a lease
- **THEN** the already-armed health guard forces ordinary runtime exit, leaves the occupied record and diagnostics intact, and issues no stop retry

#### Scenario: Installed profile and boot lease disagree about the companion
- **WHEN** a profile or lease version lacks its required companion selection or baseline, or an older version carries those fields
- **THEN** admission refuses before takeover; a profile-v2 companion selection requires a lease-v3 original sync baseline in the same boot/cgroup context with a distinct service group
- **AND** the new recovery path reports success only with a separately verified restored sync process/invocation receipt and closing admission

#### Scenario: Companion membership differs from its owner
- **WHEN** the retained companion process is observed in a different cgroup or mount/cgroup namespace from its admitted parent
- **THEN** the session permanently fails, withholds request exposure and retains effect uncertainty for independent recovery
- **AND** restoring the sampled expectation cannot clear the integrity latch; sampling does not replace the owner's qualified drainage and no-migration premise

#### Scenario: Resident session ends while ordinary Buddy remains alive
- **WHEN** the session drops or its validated connection becomes unavailable
- **THEN** its actual health owner fails permanently and the ordinary runtime exits for independent recovery; the session never starts stock from its destructor

#### Scenario: Stock changes during the takeover wait
- **WHEN** a new stock or companion incarnation, changed loaded policy, replaced group or incomplete terminal evidence is observed
- **THEN** the session does not launch or expose native work and any consumed activation remains fatal to the ordinary runtime

#### Scenario: Reloaded terminal dependency lists change textual order
- **WHEN** independently qualified terminal observations differ only in the order of their After or Conflicts dependency lists
- **THEN** the stable-state check accepts the equivalent duplicate-free lists while retaining the original raw evidence and requiring every other sampled field to match exactly
- **AND** missing, added or duplicated dependencies, changed watchdog/runtime state, pending jobs, identity changes or failed original-group proof still refuse admission

### Requirement: Main-thread service health
The installed ordinary Buddy runtime SHALL emit service readiness only after initialization and watchdog notifications only from actual main-thread progress under resident-supervisor-integration.md. Idle input polling, including the ordinary touch fallback, and active request-progress checks SHALL drive those notifications; no independent indefinite keep-alive thread SHALL be introduced. Notification I/O SHALL be nonblocking and errors, owner mismatch or expiration SHALL permanently fail that instance and reach service exit. Existing operation deadlines and input/cancellation semantics SHALL remain unchanged. Service readiness SHALL NOT grant native activation, page identity or write authority.

#### Scenario: Main loop stalls after reporting readiness
- **WHEN** successful progress callbacks stop for the watchdog window
- **THEN** no background worker emits watchdog messages, and a late callback cannot renew the expired health instance

#### Scenario: Idle input continues without a user gesture
- **WHEN** the real main-thread input loop successfully polls without a gesture
- **THEN** it may send a due bounded watchdog notification without manufacturing input, resetting the contact reducer or changing the existing observation deadline

#### Scenario: Notification endpoint fails
- **WHEN** a notification cannot be sent immediately or is attempted by a different process/thread
- **THEN** health failure remains latched and the ordinary runtime exits without retrying notification or reporting native readiness

### Requirement: Explicit installation activation precedes conversation input

A selected startup activation SHALL use the installed pinned runtime,
supervised owner, quiet input guard, and independent stock recovery. Startup
activation SHALL grant no conversation or page authority. After activation,
the first and later released Reader requests SHALL use fresh connections to
the retained process with ordinary observation and effect admission.
Unselected startup SHALL keep its existing behavior.

#### Scenario: First request after selected startup activation

- **WHEN** activation completes before the user opens a source in stock Reader
- **THEN** the first genuine released request acquires that open page without restarting Reader or requiring a setup gesture
- **AND** later requests keep the process and obtain their own input and page authority

### Requirement: Installed resident output uses the approved RM2 profile

The normal Buddy service SHALL select installed native output only with the
approved RM2 firmware, adapter, profile, Buddy executable and recovery units.
The selected runtime SHALL support Reader, Writer refinement and blank-start
through the same native acquisition and binding path. The installed interface
SHALL exclude developer fixture plans and diagnostic input commands.

An unsupported or unselected runtime SHALL retain the ordinary Reader path
and the prepared-blank successor fallback. Deployment SHALL preserve the
verified stock recovery boundary before replacing an active resident runtime.
Official package signing, distribution and companion installation are governed
by their separate release and installation contracts.

#### Scenario: Native profile is unsupported or absent

- **WHEN** the approved resident runtime cannot be selected
- **THEN** ordinary Reader operation may use its verified prepared-blank successor without claiming native insertion capability
- **AND** an occupied unrelated successor remains protected from writing

### Requirement: Blank-start placement uses an open, qualified Reader page

An explicit blank-start request SHALL use the same resident page acquisition,
insertion and binding path as Reader output. With no relevant existing binding,
the request SHALL require an identified open source and positive placement
evidence before creating the adjacent page. The initial page SHALL contain
the empty conversation presentation without synthesizing a first question,
answer, or model request. An existing compatible binding SHALL be reused
without rewriting its content. A missing Reader document SHALL produce a
refusal. Interrupted or unresolved creation SHALL require reconciliation
before any further insertion for the original conversation.

The installed native output route SHALL accept a distinct stationary
three-contact hold after complete release through the shared contact reducer.
It SHALL resolve the conversation from a current or immediately adjacent
qualified binding, or allocate a new conversation when no binding applies.
An unselected runtime SHALL leave this gesture inactive. The Reader corner
hold and existing two- and four-contact gesture meanings SHALL be preserved.

#### Scenario: Open blank notebook starts an empty conversation

- **WHEN** a blank-start request is explicitly selected on a qualified open source
- **THEN** one adjacent native page is created or the existing compatible page is reused
- **AND** neither the Ledger nor the provider receives a fabricated first turn

#### Scenario: Repeat the installed blank-start gesture on the same source

- **WHEN** a fresh released three-contact hold identifies the same open source
  and its compatible adjacent binding
- **THEN** the existing page and conversation are selected without another
  insertion, write or model request

### Requirement: Blank conversations in shared stock notebooks

The shared stock Reader SHALL accept the existing released three-contact hold
on the admitted notebook without creating a user turn, invoking a model or
exporting a note. The corner hold SHALL continue to submit handwriting.

#### Scenario: Reopen a shared conversation

- **WHEN** the selected page is already a compatible Buddy page or its immediate successor is the conversation bound to this source
- **THEN** Buddy leaves the current conversation open or selects that successor
- **AND** it preserves existing text, ink, drafts, history and the page binding without typing or inserting anything

#### Scenario: Start at the end of a shared notebook

- **WHEN** the source is the last page of the admitted notebook and has no current conversation
- **THEN** Buddy prepares output before requesting one append, even if the source has no saved ink file
- **AND** it verifies the new adjacent selection and blank destination, publishes one shared binding and writes only the conversation heading and empty input area
- **AND** the service verifies the saved heading on that page without inventing an exchange

#### Scenario: The shared target cannot be established

- **WHEN** the selection is stale, the next page belongs to another source, an ordinary page occupies the next position without native insertion support, or a prior opening remains unresolved
- **THEN** Buddy neither repurposes an existing page nor dispatches the request as a handwritten question

#### Scenario: A new question after interrupted title output

- **WHEN** a blank start bound the page but its heading never appeared
- **AND** a later handwritten question opens that same conversation with no previous turns and the original empty scene unchanged
- **AND** if the scene file was absent and remains absent, the original session and complete page order still match
- **THEN** the new question may supply its own heading using the current page and revision checks
- **AND** a repeated blank gesture alone never replays the earlier write

### Requirement: Writer refinement uses the shared placement path

The resident route SHALL use the current Writer draft and its recorded
normalized source for the existing refinement operation. The source document
SHALL match the admitted open Reader document. A fresh refined draft can
request the same native insertion or bound-page reuse as Reader. Historical
refinement receipts and changed draft, source or page binding SHALL refuse
output. Native submission and durable draft generation SHALL remain distinct
from verified page persistence and external export.

The installed service SHALL accept an explicit local Writer refinement
request naming the draft, operation, document and page. The existing
bounded Writer command SHALL submit this request to the current private
activation. It SHALL expire, be consumed once before provider work, and
require a fresh Reader-corner release on the named page and the current
generated draft. The Writer root revision captured at acceptance SHALL
remain valid through draft generation and placement. Releases on other pages and the distinct blank-start
gesture SHALL keep their ordinary meanings. The local command SHALL report
queue admission separately from generation, native submission or save.

#### Scenario: Place a locally requested refinement from its open source

- **WHEN** a fresh release on the named page consumes a current installed
  Writer request
- **THEN** the service forwards the exact refinement text to Writer and
  places its fresh draft through the same verified insertion or reuse path
- **AND** the local submitting process does not call the provider or write
  to the tablet page

### Requirement: New installed Reader exchanges show an About line

When an ordinary installed Reader question introduces a recognized or explicitly uncertain source subject, the existing authorized page renderer SHALL put an `About:` line before Q&A within the resolved page's existing format. The line SHALL be emitted once for that exchange. The renderer SHALL preserve valid Q&A on its own when the optional line does not fit the existing output bounds. A plain typed continuation SHALL NOT add About from inherited source metadata.

#### Scenario: Render a fresh exchange on an installed conversation page

- **WHEN** the current authorized Reader exchange has a recognized subject and the renderer can present it
- **THEN** the page shows that subject on a single About line above the unchanged question and answer
- **AND** a newly created page keeps its configured title and a reused page adds no title

#### Scenario: Render an explicitly uncertain subject

- **WHEN** a fresh verified Reader exchange has explicit uncertainty about its selection and the renderer can present the line
- **THEN** the page shows a neutral About line stating the uncertainty above the unchanged Q&A
- **AND** no inferred subject text is stored for later turns

#### Scenario: Render a plain continuation

- **WHEN** an ordinary typed turn continues a conversation with a stored subject
- **THEN** only the continuation content is presented for that turn

### Requirement: Real Reader requires a qualified RM1 profile

The real Reader backend SHALL refuse an identified reMarkable 1 before opening
touch, pen or framebuffer acquisition while its dedicated profile is
unqualified. Passive SDK display reads SHALL NOT enable this backend.

#### Scenario: RM1 has no qualified capture and navigation profile

- **WHEN** the kernel identifies the device as a reMarkable 1 and the real Reader backend is requested
- **THEN** Buddy returns an unsupported-profile error before opening hardware inputs or using a legacy RM2 framebuffer path.

#### Scenario: Offline operation on an RM1

- **WHEN** an existing offline maintenance or handwriting command is requested on an RM1
- **THEN** that command keeps its existing entry point and does not construct the real Reader backend.

### Requirement: RM2 Qt development preview

The installed Reader SHALL use the Qt editor plugin only for an explicitly
selected development package whose firmware, kernel, editor, companion,
plugin and native profile match the approved set. Only the supervised
editor SHALL receive these Qt startup options. Stock recovery SHALL start
without them.

#### Scenario: A question precedes another ordinary page

- **WHEN** no current or adjacent conversation resolves and Reader confirms an ordinary page immediately to the right of the original source
- **THEN** recheck the source, session and page order, insert one conversation page between the originals and verify it is selected before calling the model
- **AND** keep the original page identities, order and content intact

#### Scenario: A component belongs to another build

- **WHEN** any required component or the platform differs from the selected profile
- **THEN** refuse the session without replacing the stock editor or trying a different adapter

#### Scenario: The preview ends

- **WHEN** the installed supervisor exits after session handoff
- **THEN** use the independent recovery path to restore the stock editor and its matching companion

### Requirement: Reader questions in longer notebooks

The installed RM2 Qt preview SHALL support up to 256 original notebook pages plus one new conversation page. It SHALL preserve the complete ordered history at capture and after reopening. Increasing the page count SHALL NOT expand the content supplied to the model.

#### Scenario: A question in the middle

- **WHEN** a supported longer notebook has an ordinary page to the right of the question
- **THEN** insert the conversation between them under the same identity and order checks as a shorter notebook and retain all existing pages

#### Scenario: Reopen at the supported limit

- **WHEN** a 257-page notebook already contains a verified adjacent conversation
- **THEN** Reader can use that binding without a second insertion and the stored capture remains readable

#### Scenario: A fresh insertion would exceed capacity

- **WHEN** the notebook has 257 pages and no usable adjacent conversation
- **THEN** refuse before insertion without writing to an ordinary page or sending a substitute request

### Requirement: Installed Reader retains request-scoped refusal at the legacy page limit

The legacy installed resident profile SHALL admit at most 17 pages for capture and at most 16 existing pages for a fresh insertion. An oversized order or a definite source observation refusal SHALL end that request before capture, provider dispatch or native effects. On a healthy runtime Buddy SHALL release the input guard and allow the next distinct request. The installed Qt editor profile SHALL use its own page-order limits.

#### Scenario: An oversized legacy notebook is followed by a supported notebook

- **WHEN** a legacy request encounters an oversized complete order or its adapter's definite observation refusal
- **THEN** the original request ends without modifying the source, and a distinct later release can reconnect under a fresh guard on a supported notebook.

Source: [profile-specific insertion and capture limits](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/workflow/resident_source.rs#L48-L59) and [ordinary capture admission](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/workflow/resident_source.rs#L1535-L1567).
