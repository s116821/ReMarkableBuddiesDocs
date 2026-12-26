# Design

## Prospective mathematical layout policy

The separately opt-in [math profile](math-layout-profile.md) adds only a general
instruction part and distinct profile identity. It retains existing request and
response fields, partial parser, context capture, limits and transport. Preserve
default, v1 and original v2 bytes; do not silently replace a failed profile.
Closed mathematical fragments can remain inert LaTeX strings, but unknown
structural attachments cannot be represented by the existing textless uncertainty
span. The prompt must conservatively mark the enclosing expression uncertain;
this limitation does not waive the required positive-structure qualification.

## Current behavior and ownership
Delivered local corrections retain explicit confirmed sample/text pairs under Handwriting1. Reader's existing two-pass analysis and Writer generation do not consume them. The shared LLMEngine supports text/image parts and cooperative progress callbacks. Its default execute_with_progress checks once before execute; arbitrary engines cannot be forcibly preempted. The configured OpenAI transport separately owns, cancels and joins its worker. The configured OpenAI-compatible transport bounds a response to10 MiB and4000 completion tokens. Reuse it; do not add a worker, dependency, model installation or new persistence format.

## Proposed operation
A new handwriting_transcription command module owns admission, exact context capture and a held report. Extend the existing retrieval::notebook normalizer through normalize_with_confirmed_context; reuse its strict PNG container checks, image decoding, ordered page reply parser, source identity and production progress path. Do not add a parallel OCR parser. Existing normalize remains the no-context wrapper. It preserves the reply and report schemas, while the WholePage instruction and derived identities reflect the effective limits described below. Its public typed run function accepts an already selected engine and progress callback so both applications can later reuse it. The CLI resolves effective provider configuration only after input/context admission and before invocation. It does not start the device, native workflow or a sync worker. REMARKABLE_BUDDIES_CONFIG selects the config exactly as for the existing handwriting command.

The target is one explicitly supplied historical page with asserted nonnil document UUID and positive page number. The request selects exact examples, not an implicit profile-wide search. Null context means no Store is opened. Non-null context requires a profile and one to three distinct correction/revision pairs in caller order. Open the existing Store once, retain ordinary/local-domain ownership and validate selected-mode and legacy-publisher exclusion before reading. Capture at most4096 envelopes/8 MiB once, restricted to the requested profile/keys. Reuse the correction provider's lineage/identity/media rules through typed shared helpers, not a second permissive decoder or JSON report round-trip. Each selected correction must have exactly one active supported value head equal to the requested revision and an available verified original PNG. Any stale/conflicted/tombstoned/unknown/incomplete example refuses the entire context before calling the engine. No fallback to no-context, historical heads or another profile. Every selected example must additionally pass the existing notebook static PNG container checks (complete framing/CRC/IEND, no trailing bytes, no APNG), within its unchanged correction size/dimension/pixel bounds. Reuse those checks alongside the existing single sequential bounded decode; do not create another decoder or enlarge the budget. A sample may be valid retained correction data yet ineligible for this stricter consumer. Return context-unavailable before invocation with context=null for any such selected example, without rewriting/invalidating the stored record, partially publishing admitted descriptors or falling back. Record complete eligible context as captured facts, not a promise it remains current after the report is released.

## Resource and output bounds
Target admission reuses the existing notebook PNG container/decoder, lowered to one page: at most8 MiB compressed, dimensions1..4096 and at most8,000,000 decoded pixels with64 MiB allocation cap. Each retained example keeps the delivered correction bounds512 KiB, dimensions1..2048,4,194,304 pixels. Input cap12 MiB plus one rejection byte, one target only; examples are references, never paths. At most three examples plus target means at most9.5 MiB compressed images and20,582,912 pixels, decoded sequentially. No resize, crop, recompression or sample substitution is performed for admission. Original/corrected example texts are individually at most4096 UTF-8 bytes, retained identity descriptions are not sent. Prompt text excluding images is at most32 KiB after JSON serialization and complete serialized prompt descriptor at most24 MiB, matching the existing maximum. Refuse rather than truncate. Use lowered Options for the one target: model reply at most16 KiB before the existing strict pages parser, target transcription at most4096 UTF-8 bytes, normalized result and complete emitted report each at most32 KiB (the report includes its final newline). Three confirmed examples are context, never counted as target pages or emitted as source units. Existing HTTP response cap remains10 MiB; this module does not claim that its smaller parsed-text cap bounds the complete HTTP wire response.

## Data and prompt separation
WholePage renders the effective per-page text, aggregate text and complete JSON response byte caps from each call’s Options. Default notebook normalization uses 32,768 / 131,072 / 131,072 bytes and typed receiving uses 4,096 / 4,096 / 16,384 bytes. The strict pages reply and whole-page abstention rule remain in effect. With selected examples append the exact context instruction in prompt-v1.txt: use examples solely as possible reading references; transcribe only the subsequent target historical page. Append a JSON descriptor for each example immediately before its image, then the unchanged target page manifest/descriptor/image last. Descriptor is a compact JSON map with sorted keys corrected_text,index,kind,original_text, with kind=confirmed-example and one-based index. Other prompt-part/map keys retain the existing sorted-key json! serialization. The original ordered payload and Profile vectors in identity-vectors.json are historical v1 prompt evidence. Current WholePage vectors live in the Buddy test fixtures. The context instruction is sent with its exact bytes with no trailing newline; target contains no unverified expected answer. Caller cannot supply a system prompt, arbitrary instruction or model parameters. A typed context owns only validated retained examples and cannot be constructed from arbitrary unchecked caller text. Context source links are caller assertions; exact sample hashes and captured revision provenance do not prove native ownership. LLMEngine has no tool capability. Delimiters and fixed ordering reduce accidental instruction mixing; they do not prove adversarial prompt-injection immunity or transcription accuracy.

## Identity and backward compatibility
WholePage without context uses Profile protocol 1, prompt revision transcribe-visible-v2 and extractor prefix notebook-ocr-unverified-v2:. The prompt bytes and derived identity values reflect the corrected instruction. The target source image-set digest recipe and NotebookText schema remain the same. Exact serialized field order is Profile(protocol,prompt_revision,caller_model_profile,confirmed_context); confirmed_context(profile,examples); each example(correction,record,revision,sample_sha256,original_text_sha256,corrected_text_sha256). All text hashes use exact UTF-8; sample hashes use exact retained PNG bytes. The nullable field is omitted entirely in no-context serialization. New with-context results use Profile protocol2, prompt_revision=transcribe-confirmed-examples-v2 and an added confirmed_context field containing profile plus ordered correction/record/revision/sample/text digest descriptors, never image or text content. The extractor prefix is notebook-ocr-confirmed-v2: plus SHA256 of that exact compact serialized Profile; it cannot collide semantically with the no-context namespace. Target source_sha256 retains the existing page-image-set-v1 recipe and includes only the target pages, not examples. Existing prompt_sha256 covers every serialized prompt part including examples and target in order. response_sha256 covers the exact model reply. Selected revision-only changes affect the typed profile/extractor identity even when every prompt byte is unchanged, as the one/revision-changed vectors demonstrate. Prompt identity reflects serialized payload bytes: sample/text/order changes alter it only when they actually change those bytes; swapping byte-identical example payloads need not change the prompt. IDs/revisions are not sent in example descriptors. No Source3/Conversation3 allocation or source cache install occurs. Freeze literal Unicode/order/context hash vectors and independently verify them before implementation acceptance.

## Calls, cancellation and uncertainty
Check progress before context work, after capture, before adding content, immediately before invocation and after return. Arbitrary engines must cooperate with progress to stop during a call; the default trait callback does not provide mid-execute preemption, joining or an enforceable wall-clock bound. For the configured OpenAI transport, the existing request path repeatedly invokes progress and cancels/joins its owned worker on refusal; reuse that path without adding another worker. Caller checks after return reject stale/canceled results from any engine but do not retroactively prove that ignored work was interrupted. Exactly one execute_with_progress invocation is permitted per command, no automatic retry/fallback. Repeated explicit invocations, including the same caller invocation UUID, are new calls: no durable request/response receipt or idempotency promise exists. Mark provider_attempt=called immediately before entering that method, meaning invocation was attempted, not proof of HTTP transmission/acceptance. Failures/cancellation once called leave remote outcome unknown; no rollback or learned state is claimed. No Store staging/commit occurs anywhere.

## Lifetime and privacy
The actual LocalCorrections/mode ownership stays inside the held transcription report through write_to success, error or drop, as in the delivered correction provider. Failure paths must not leak the guard. With null context there is no Store lease. The explicit report may contain the proposed transcription; routine logs/errors expose fixed codes/counts only. No target/example image, text, request body, private path or credential is logged. stdout failure does not trigger another report, call or mutation.

## Typed normalization outcomes
The internal normalizer exposes a typed outcome/error boundary for the new caller; the old normalize API preserves its Result<NotebookText> behavior by mapping typed failures without changing default output. Existing model reply status blank produces one empty target unit and blank_pages=[page]. unreadable returns the new command's explicit unreadable status with result=null, never a successful empty document. Other malformed replies use invalid-response. No text is accepted from an unreadable page or JSON with duplicate/unknown/mismatched page entries. Model output is unverified even after schema admission; a valid JSON answer masquerading as text is not semantically detected by schema alone.

## Evidence and integration limits
Actual Store tests must cover exact-revision capture, profile isolation, conflict/tombstone/orphan/missing/corrupt media refusal, publisher exclusion through provider and failed output, and no commit. Add real retained-record controls for APNG and trailing/incomplete/CRC-invalid container refusal: show the sample was admitted/retained under the storage contract where applicable, then show this stricter consumer refuses before engine invocation with null context and leaves original records/media unchanged. Capturing fake engines exercise the extended existing normalizer and ordered production payload, not a second transcription implementation. Verify the default and typed receiving limits against emitted WholePage prompts and test the typed receiving boundary. Freeze the revised prompt/profile vectors and keep the original vectors as historical evidence. The context path must emit no example as a target unit. Actual CLI subprocesses cover exclusive flags and refusal before Store/provider startup. Cancellation controls distinguish a cooperating engine from a deliberately noncooperating default-engine double: post-return stale-result suppression is tested without falsely claiming preemption. Configured transport cancellation/joining remains covered through its real local HTTP fixture path; rerun affected transport controls if refactoring changes that path. Add a revision-only runtime vector asserting changed extractor/profile but unchanged prompt, alongside payload-changing cases.

Live evidence is a separate required delivery gate: select new representative retained fixtures for connected cursive, shorthand/technical operators, ambiguous/absent writing and unrelated/misleading examples; establish independent ground truth and exact expected refusal/facts before calls. Compare no-context and selected-context conditions on identical target bytes, bound at most eight calls total with90s timeout each. Preserve every outcome, including degradation; no easier replacement, repeated success fishing, training claim or reuse of old closed experiment as current qualification. Publish only shareable fixture material. If representative fixtures or live access are unavailable, leave the gate open and do not merge. Full Reader/Writer integration, performance, real pen input and efficacy beyond those bounded cases remain later scope.

## Implemented admission refinement, qualification pending
Source66 uses a narrowly named existing-store handwriting custody entry over the unchanged maintenance constructor, with typed Busy/Unavailable/Unsupported refusal. It does not invoke the initializer or clean staging/publish capabilities. Existing layouts are validated before ordinary/local-domain mode admission; selected mode remains refused. The caller keeps any acquired context owner through failure output as well as successful normalization. CLI signal polling occurs on its existing thread at progress points, with no wrapper worker. These source choices remain subject to current-head execution and independent implementation review.

## Opt-in partial v2 precode

The [v2 review contract](partial-v2-review.md) fixes envelope precedence and
exclusive report slots. Use the exact UTF-8 bytes in
[prompt-partial-v2.txt](prompt-partial-v2.txt) and
[context-instructions-partial-v2.txt](context-instructions-partial-v2.txt).
Neither literal ends in a line break. Keep the original default and v1
literals in their existing paths. After the optional examples, serialize the
manifest using the existing serde_json Value ordering, so the exact
single-page v2 manifest is `{"pages":[7],"protocol":2}` for page 7. Keep the
original image label and descriptor construction.

Use typed Profile serialization order for the extractor hash and the
existing Value serialization order for the exact prompt descriptor and report
bytes. The latter sorts object keys recursively and appends one LF only to
the final report. The response hash covers the raw provider reply bytes.
See [offline v2 vectors](partial-v2-identity-vectors.json) for compact UTF-8
profile, payload and report bytes, hashes, malformed-envelope controls and
representative v1 compatibility controls. The older identity vectors remain
unchanged. These are offline serialization vectors, not recognition fixtures.
## Structured mathematical result extension

Implement the separately opted-in version 3 boundary specified in
[structured-math-contract.md](structured-math-contract.md). Keep the existing
whole-page and partial branches unchanged. Use the same provider/custody path
and existing serde stack; a finite typed math tree preserves unknown child
slots, with normalizer-owned provenance and no rendering or automatic consumer.
Representation and source accuracy remain separate acceptance questions.


## Proposed handwriting-scoped ready-notebook policy

The current handwriting entry delegates to open_existing_inner(selected_aware=true),
whose NotebookAdmission::Deny intentionally excludes notebook4. This is a
pre-existing bounded-consumer gap, not a delivered-main merge regression.
Introduce a distinct handwriting admission policy in the existing constructor
(or an equivalently narrow private entry), retaining selected-aware legacy
validation while adding4 to the existing ordinary-notebook validation branch.
Do not reuse ReadyOrdinary verbatim: its notebook-only gate would regress legacy.
Do not broaden Deny, public open_existing, mode/archive/outbox/restore or other
maintenance callers. Preserve their current selected/sync boundaries.

For notebook4, reuse validate_ready, definitely-empty selections/history, complete
recovery/local-manifest and ordinary-local mode checks already used by the scoped
preference/ready receiving admissions. Keep the existing real store lease,
LocalCorrections and ConfirmedContext/report ownership. No new store engine,
worker, implicit mutation, same-path initializer fallback or lifetime wrapper.
No null-context Store probe. Existing typed errors/identity recipes are unchanged.

The smallest production delta should be confined to the handwriting-specific
maintenance constructor/policy and its inclusion in the existing notebook-local
validation branch. Actual controls span existing storage/provider/transcription
and CLI tests; do not fake format4 by editing a legacy format number alone.
Use explicit preparation only in setup, release setup owners before reopening,
and retain the report owner during competing mode/OS-lock/output checks.

Standalone capture opens its own Store. A live Reader/Writer operation already
owning that Store must not call this path unchanged: that would contend with the
existing owner. A future runtime integration requires a typed same-Store
capture/handoff tied to its source/cancellation/dispatch lifetime. That is outside
this increment; no automatic profile search or hook activation is included.

Simulator impact: no Reader/Writer/simulator route changes are selected. Extend
real local family fixtures and fake-engine regression coverage for this admission
boundary; existing runtime scenarios remain unchanged. These controls establish
storage/admission/custody, not real-pen, live recognition or learning efficacy.


## Runtime integration successor

The prior standalone sections describe their historical increment. The proposed
[runtime contract](runtime-integration-contract.md) now specifies the exact separate
caller/selector and same-Store handoff needed for ordinary Reader/Writer use,
including configuration, recency/16-candidate-window/three-output policy, partial/failure
behavior, actual payload/receiving adapters, custody and explicit confirmation.
It is precode only. Existing low-level explicit selection stays exact; no standalone
Store reopen is installed into runtime. Native input attachments remain open.

## Handwritten instructions in Writer

Writer reads the instruction before it extracts content for the note. Include eligible examples in that first recognition request even when Reader is disabled. Keep the existing limit of three examples and exclude the target image. For a current-page draft or export, reuse the same selection during extraction because both steps read the original image. A cropped region or a whole notebook has its own target images and requires separate selection. The examples describe handwriting only. They cannot select an action, authorize an export or supply content for the note.

Use the same evidence that labels the request in conversation history. A handwritten instruction can own the original capture directly. For a page or notebook draft the capture can instead belong to a preparation turn in the same exchange. Verify the interpreted request, its normalized source, the preparation turn and the original capture together. Keep the request's identity for the example. An unrelated picture, a typed refinement or a later answer cannot supply the original words.
