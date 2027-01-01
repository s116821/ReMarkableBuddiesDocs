## Context

The current service captures the source, routes the request, verifies the interpreted question and generates an answer before it decides where to put the answer. A successful insertion can therefore look like a missed gesture for much of the request. A write to a notebook requires the correct destination. Opening the conversation requires the source and its page association, both of which are available earlier.

## Decisions

For each Local page association or follow-up capture, index the borrowed records once by namespace and record ID. A missing key, a conflicting key and a single deleted record have distinct meanings. Include conflicting versions even when their payload no longer names the conversation. Use the same view for chronology and for each saved request and receipt. Discard the index after that inspection. A subsequent page check takes a fresh snapshot.

Local conversation checks used to locate each original transaction member by scanning every stored revision for its object hash. Keep the revision and transaction memberships with each committed object descriptor in one in-memory index. Rebuild it from the same accepted manifests and records on reopen. Resolve members in manifest order and verify the exact descriptor, revision, bytes and original transaction as before. A missing member or ambiguous transaction still stops the read. This changes neither persistent data nor when the page and evidence are checked.

On Local and Shared handwritten openings, selecting body text and entering the permanent heading form one keyboard operation. Verify the live document, page and order before starting, claim the first write once and check the blank scene. In Shared mode keep the selection pinned, recheck the page after claiming the write and hold the pin through the title. The same checks apply to an eligible unstarted blank page reopened in the same service run.

Release the shortcut keys and check for interruption before typing. Keep checking the session, input and installed profile before each character. This avoids a page read between the shortcut and the title. It does not make the keys atomic or detect an independent page change with no input signal mid-operation. On interruption, stop without replay. Blank Start, cursor movement through existing text and subsequent writes keep their separate checks.

When a Local question reuses an existing conversation, verify the selected page before starting a new save watch. A page reopened after an editor upgrade already has that watch. Preparing the renderer only reads the binding and saved scene. Leave the next live selection check to the input step. Both direct insertion and keyboard input check the document, page and full order there. Keep the saved-scene comparison and preserve the captured request if the user leaves.

The native editor captures the visible notebook with its paper and creates a page using the source template. On supported patterned paper, use the captured pixels for the question and the saved scene for evidence of handwriting. Comparing lines on the paper to a rendering of ink on white would reject a real question. For a new patterned target, require matching paper on the immediate source and an unwritten or verified empty scene. Paper alone never establishes a page binding or permits a write. Keep the existing Blank checks for swipe-only append and visual recovery.

On submission, retain the source page identity and the capture from which the request will be read. Start opening the conversation as soon as those are available. Reuse the normal placement logic for new and existing pages. Carry the selected destination forward with the same request. The source stays the input to the model after the screen changes, including when Reader and Writer share the gesture and routing requires a model call.

Opening the page is a separate user-visible effect from publishing an answer. Check response formatting, text fit, and output destination when publishing the reply. If the person has left the conversation, keep its outcome for that conversation. An unrelated page must keep its contents. When a reply cannot be completed or displayed in full, use the existing fixed user-facing failure categories. Group equivalent failures where they lead to the same next step for the user. Keep provider payloads, request identifiers and diagnostics in the service log.

Submit the permanent heading as soon as the Local or Shared conversation opens on a verified writable blank page, before preparing the recognition payload or dispatching its worker. For the ordinary installed path, this includes a previously opened conversation whose first write is still available. The separate stock notebook package verifies an existing blank binding under its own write guards. Continue into recognition without waiting for the heading to save. At publication, verify the heading submission against the current conversation before appending the question, answer or failure reply. If that check cannot establish a safe append, retain the result with the original conversation using the existing write safeguards. Preserve existing headings and user edits. A save can replace the page file in two steps. Discard the old snapshot as soon as its file moves away. A completed save for the same page permits fresh readback. Keep the original deadline and never repeat the text input.

The earlier text-fit change made a fully formatted answer a prerequisite for page creation. For ordinary handwritten submissions, this proposal supersedes that ordering and preserves the text-fit check at the actual write. A response that cannot fit still belongs to the conversation the user has already opened. [Earlier text-fit change](https://github.com/s116821/ReMarkableBuddies/pull/187)

Use the page operation's completion and the current destination at the point of writing. Reuse observations that still establish the needed facts. An additional full-page capture or service query on the ordinary path needs an identifiable state change or new question to answer. This change introduces no workflow timer. Pending feedback, when supported, belongs on the Buddy page and may update when the request state changes.

For the installed Reader save witness, compare the saved exchange against the original scene for the request. The retained baseline can prove the order of distinct exchanges when the new exchange precedes prior history and the earlier paragraphs, formatting and scene records match. A first exchange on a title-only page and incremental saves for the same exchange use the same original baseline. This readback cannot position a caret, establish the live input boundary or qualify placement on its own. Keep the stored reply when the native save cannot be confirmed.

On the supported RM2 3.29 stock notebook path, the hold indicates the person has finished writing. Retain the saved selected source and use its available handwriting after opening the intended adjacent conversation. The post-opening check establishes the distinct destination and its association with the original source. This scope does not ask the service to classify the rest of the screen or time the pen save. Record the observed opening and reply directly. No screenshot artifact or new workflow timer is required.

### First heading in the stock notebook package

On the separately packaged RM2 3.29 `--stock-notebook-reader` route, attempt the heading once after binding and verifying a fresh blank insertion or reopening an eligible previously bound blank page. For an existing page, verify the original binding and blank scene revision, confirm the original owning tablet and require no prior conversation history. Keep the normal live page, write permission and Shared ownership checks. Do this before preparing source images, capturing context or sending a model request, including when a combined Reader/Writer mode still needs routing. Do not wait for the heading save before dispatch. Other reuse and Blank Start keep their existing behavior. Leave unverified scenes and pages with existing history on their existing paths. Use the existing live target, binding, cancellation and selected-effect pin checks. If source rendering or another later step fails, reuse the submitted heading for any verified append. Leave uncertain input alone and never retype the heading.

### Reopening an unwritten Shared conversation

On the installed native Shared path, a new ordinary handwritten hold on the same source can reuse the original adjacent binding after an interrupted first opening. Before treating it as a first write, verify current ownership, the selected page and session, the original binding and blank scene, and the absence of a prior turn, first-write claim or uncertain write. On binding publication, remember the exact binding revision for the owner in memory. Keep only that owner's most recent unstarted Shared opening. Forget it before the first keyboard input, even if the input fails. Empty files alone and restarting the service cannot grant permission. This adds no disk write, timer or network request. Submit the permanent heading once before recognition, without waiting for it to save or adding a timer. Apply the existing publication checks to the question and answer on that page. Keep explicit Blank Start, reuse of nonempty history and Local behavior unchanged.

### Opening connection for the first heading

Keep the installed native opening connection through the immediate first-heading attempt. Recognition preparation and dispatch follow the attempt without waiting for saved readback. Before keyboard input, verify the live page using the existing target and input guards. Release the connection when the heading attempt ends, or clean it up if feedback is skipped. A later write reconnects and checks the live page again, even if recognition outlasted the opening connection. Do not retry the heading or page opening. Keep the existing progress behavior on reused conversations and the separate Blank Start path. This ordering introduces no timer.

### Waiting for input

The installed service used to check ownership twice per idle pass and sleep for 10 ms. A quiet RM2 spent about half of one core in the service over eight minutes. The counters measure the whole service. Measure again on the same hardware after installation.

Let the kernel wake the service on input or an active notebook visit watch. Cap a silent wait at 250 ms so owner loss and changes to the input device list are still detected without user input. This cap applies only between requests. Held contacts, unsettled page saves and the editor's draft listener keep their 10 ms check interval. Leave a submitted draft on its connection until its page save matches. Each wake leads to fresh checks. No timeout proves a gesture or grants permission to write.

### Page reads during opening

An ordinary page observation or source capture used to read system service state twice before querying the companion broker, twice immediately after the query and twice after the device replied. The broker lookup only reads ownership. Start it after checking the live process, input, lease and deadline. Keep the complete pair of service samples immediately before the SDK call and another pair before returning the result. The same group, policy, invocation and job comparisons apply to each pair. A failed check ends the request. No service state is cached between operations.

Single reads, including selection checks and output readback, use those independent boundaries. Ordinary installed native opening uses a closed pair when `CaptureSource` follows `Observe` immediately on the same retained connection. Use one complete broker and service check before `Observe`, a fresh complete check after a successful `Observe` and before `CaptureSource`, and a complete check after `CaptureSource` before returning the pair. The middle check closes the first read and admits the second. No result is cached between checks. No callback, unrelated work or connection access is exposed between the requests.

Give each request its own operation ID. Build `CaptureSource` only from the successfully observed page and full order under the existing bounds and applicable page limit. Preserve each request's deadline and the input, ownership and health pulses. If observation, validation or the middle check fails, stop before capture. If capture or its final boundary fails, withhold the pair. Reconnect, development capture with its own time budget, insertion, recovery and final provider delivery keep their separate checks. The SDK timing includes transport progress and ownership polling. It excludes the surrounding service checks and cannot establish when the e-ink display changed.

### Checking selection after inserting a page

The editor can create a page without selecting it. Keep the separate selection read and compare the document, page and complete order. The last check of the journaled insertion already verifies the broker and reads the services on both sides of the process group check. Let it also admit the immediate selection read on the same installed editor connection. This removes one broker lookup and two service reads without changing any check on the insertion itself.

Only an exact insertion receipt can lead to the read. Use distinct operation IDs and keep the original overall deadline, the 30-second insertion limit and the separate 10-second read limit. Keep the read's input and runtime checks and full closing check. A failure during selection leaves the insertion receipt intact and follows the read failure path. If the source is still selected with the new page immediately after it, the existing single forward navigation remains available.

### Installed files during a live progress check

During a page read or insertion, each progress check walks the same directories for several installed files. Open each distinct directory once from its verified parent, without following links. Compare each file's retained descriptor and freshly opened name against the original metadata. Then reopen the directories from their retained parents, from children back to the root, and confirm identity, ownership and permissions. Discard the handles before returning. Startup before the editor has an identity and recovery keep their independent walks. Measure the effect on the tablet separately from the directory count.

A live page read checks input before and after the service queries, between samples and while waiting for a reply. Poll once at each of these points. If the input stream splits a possible repeat gesture across two reads, the observer can still finish that frame within the poll. Keep both polls when a separate ownership check runs between them. Check the original deadline before and after each input-only poll and preserve the distinction between cancellation and a failed input device.

### Validating the live vendor service pair

For a retained live session, keep the firmware, kernel, pinned artifact, ownership, cancellation and deadline checks before, between and after the service samples, and while waiting on a slow bus read. Validate the immutable captured pair using the existing policies for both vendor services in both samples and compare against the original stopped state. The comparisons consume the captured values and need no separate firmware, kernel or three-artifact pin reads at each of the four policy validations. Each live session check still takes a fresh pair. Startup without a live runtime identity, bootstrap and recovery retain their existing validation paths.

### Checking a page for a saved conversation

The ordinary source, its neighbor and a newly inserted page can each have no saved conversation. Check the root and the exact page binding in the Store index under one lock. If either is absent, read only those keys and the unavailable commit count. Resolve root errors first. With both keys present, inspect the full conversation under that lock, including foreign claims, conflicts, tombstones and linked evidence. Keep live page identification and selection independent of this lookup.

### Display format for an already-open Local page

For a Local heading, a handwritten question or an append below either, read the page binding and conversation root together. Verify the exact opening receipt and binding revision, the root's link back to the page and any required result revision. These two records suffice to select the display format. After renderer setup and prefix readback, verify that the full association is current and recheck any stored evidence before input. An unchanged in-memory index alone cannot establish that the referenced files are intact. Preserve the live page, order, session and first-write checks. Other routes keep their existing placement and binding checks.

The first heading on a newly created Local page can use the full inspection already made after binding. Start watching the store index before that inspection. Only an empty conversation containing its root, binding and plain receipts has no external request evidence to reread. After setup, confirm that the index has stayed unchanged. Any publication, even for a different conversation, requires a fresh inspection. The watch ends with this heading. Recovered and reopened pages, questions and answers still use the full check.

### Reopening an adjacent conversation

On an RM2 with native insertion and stock notebook swipes, the captured page order can guide a return to an existing Buddy page immediately to the right. Use it only on the same editor connection. Check the saved binding, then check the live document, source and full order just before the swipe. A change stops the swipe. A repeat press still requires another live check after release. Wait for the expected adjacent page to be selected and confirm its binding before using it. Reconnecting still requires a fresh observation.

For the immediate Local handwritten reopen, compare the existing inspected insertion binding with the confirmed journal evidence from that source. Match conversation, document, source, target and the original before and after page orders. Both operation IDs remain independently validated and stored. This historical match adds no authority to navigate or write. Before swiping to that exact inserted neighbor, reuse the fully inspected association only if the entire in-process Store index is unchanged since before the inspection. A commit, import, availability loss, index reload or different destination requires the prior full pre-swipe lookup. Keep all operation checks, live source and order checks, full selection and binding revision verification after the swipe, and subsequent write checks. Other or unresolved attempts retain their full checks. This uses no conversation cache, persistent token or timer.

### Conversation editor

The editor checks the session before and after talking to the broker and the tablet. Previously each full check read the services one at a time, including repeated queries for the same service. Use the page reader’s grouped service lookup at each of those same points. Read Buddy, its recovery helper, the stock editor and the optional companion together on both sides of the process group check. Verify the selected installation throughout. Keep the existing broker, draft and edit checks, operation deadlines and recovery logic. A failed check cannot authorize a retry.

An edit on the existing connection goes directly to the runtime's broker and action checks. The first broker check, or the action check when there is no companion, verifies the session before any exchange. A separate preflight protects the operation that closes and replaces a connection. Running that preflight on an already connected edit used two extra service batches without an intervening operation. Keep full checks during edits, including after journal reservation, and before accepting the result.

### RM2 3.29.2.1 baseline

After a physical lower-right hold, the service on the [December 21 build](https://github.com/s116821/ReMarkableBuddies/actions/runs/50740084464) opened a new conversation before the first model request. The times below come from the service journal for [`38f91b01`](https://github.com/s116821/ReMarkableBuddies/blob/38f91b011d2ce652596e7b1bbe6cb5a289a411a5/src/workflow/mod.rs#L387), measured from release. Durations overlap where one operation includes another.

| Event | Time since release | Duration |
| --- | ---: | ---: |
| [Source image received](https://github.com/s116821/ReMarkableBuddies/blob/38f91b011d2ce652596e7b1bbe6cb5a289a411a5/src/workflow/resident_source.rs#L1764) | 3.31 s | 1.84 s |
| Insertion returned | 5.16 s | 1.38 s, including 0.64 s in transport |
| Conversation opening finished | 7.31 s | 3.99 s |
| [Handwriting request returned](https://github.com/s116821/ReMarkableBuddies/blob/38f91b011d2ce652596e7b1bbe6cb5a289a411a5/src/llm/openai.rs#L196) | 12.07 s | 4.76 s |

The [old parser](https://github.com/s116821/ReMarkableBuddies/blob/38f91b011d2ce652596e7b1bbe6cb5a289a411a5/src/workflow/orchestrator.rs#L271-L272) rejected the recognition response because it lacked the expected heading separator. The answer request never ran. [The modeled retry](https://github.com/s116821/ReMarkableBuddies/pull/691#issuecomment-7926266909) covers local formatting and reuse of the empty page. It cannot establish display time or a successful physical reply. Keep these observations separate from the [simulator’s virtual navigation time](https://github.com/s116821/ReMarkableBuddies/blob/38f91b011d2ce652596e7b1bbe6cb5a289a411a5/docs/simulator.md#fidelity-and-hardware-boundary). Do not add waits based on this sample.

Compare the same events on the next build. Use `resident.editor_exchange` for the editor work and record the first visible change separately. A retry on an existing page measures reuse, so compare insertion only with another new page.

### Unusable Shared Reader recognition

A successful transport does not establish a valid reading. For a malformed or oversized reply, missing reading, unresolved intent or invalid Reader interpretation, keep the original source and failed exchange. Show the existing sanitized request-failure notice once on the verified fresh or reused conversation owned by this tablet. Keep unverified text out of the exchange. Stop before an answer call, Writer routing or retry. Context-only processing and superseded, unowned or stale requests gain no write authority. Treat explicit `none` as no selection and keep valid marked-only clarification on its existing path.

## Verification

Observe the ordinary service at the point where it sends the first provider request. The intended conversation page must already be current. Exercise both a one-page notebook and an existing adjacent conversation. Refuse one opening and check that the provider receives zero requests. For a successful opening, delay the provider response and then release a success or a failure. Check the outcome in that same conversation. On the installed tablet, record gesture release, visible page opening, first provider dispatch and visible reply separately. A page saved on disk alone cannot establish when it became visible.
