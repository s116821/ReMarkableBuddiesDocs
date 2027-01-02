## Context

Buddy captures a marked source page and opens or reuses an adjacent conversation page before asking the model. Its foreground writer sends input to the page on screen, which can change while the model is answering.

## A touch leaves the question unchanged

The saved question can match the input check even when the draft is empty. Read the draft first, then check any unconfirmed question against the exact saved text once, even if the save notification was already consumed. On a matching revision, ask the existing visit handler to check the page before starting the next Return listener. It must still verify the binding, saved text and live editor. A different saved draft keeps its normal input path.

The live editor can see typing that has not reached disk yet. If it refuses the edit before changing text, use the conversation revision returned by releasing the write claim to listen for Return. An unknown outcome keeps the claim. No timer, new model call or simulated input is needed.

In Shared mode, only the running service's saved handwritten question can qualify for delivery on the same visit. Compare the current page revision with the exact question save. Keep the existing selection, session, page, text and edit checks. Typed replies and failure notices still need a fresh visit for deferred delivery.

If the editor explicitly rejects the handwritten edit before mutation, settle that exact pending operation as having had no effect. Restore the generated answer without a completion record and use its new revision for Return. An absent reply, an uncertain result or a different selection cannot establish refusal.

## Session loss

Use the existing request guard to detect loss of the service or session during a provider call. Leaving the page keeps the request alive. An accepted replacement message follows the existing continuation rules.

If the original selection, document and settings still match, retain the captured input, any verified question and a canceled outcome together. A cancellation record belongs to history alone. It cannot authorize a page edit or supply a model answer to the next turn.

When a typed question was already saved, reuse the editor's verified input boundary with the new canceled reply revision. Reopening must match the local binding, latest conversation revision, page placement and saved transcript. The cache carries no message text. A new draft still requires explicit Submit. A canceled first typed question leaves a blank chat without a document source.

In Local mode, a confirmed cancellation advances the conversation revision even though the tablet still shows the same question. Save the input boundary against that exact revision using the question the editor already verified. Keep the canceled request out of the next answer. The cache grants no page edit, retry or Undo. A newer submission owns its own input.

## Local handwritten questions

Use the size of the actual editor insertion, including the About line when it fits. Reserve 2,048 bytes of transcript space for a reply on first use and reuse. Check the complete exchange again when the reply arrives. The 512-character limit applies only to simulated keystrokes. Recognition limits stay unchanged.

If the first heading saves during the answer request and the provider fails, insert the question and notice together at the verified heading. Use the existing claim and save watch. A changed draft, rejected edit or uncertain result must never cause a second write.

## Typing during an answer

If a typed request fails while the user is composing another message, protect the draft before attempting to insert an error. Reuse the saved question and the recorded failure on the same page. Keep the normal error reply when the input is clear. A new message still requires Return. Never retry the failed request or treat it as an answer.

In Shared mode a clarification can leave the submitted request as the latest turn. Remember the verified text boundary with that exact local turn revision. On reopening, check the binding, page placement, transcript and current conversation again. Restore only the ability to type. A clarification cannot authorize an export, even if the conversation includes an older note.

A saved typed or handwritten question already establishes the exact heading, exchange and earlier history. When generation finishes, consume a queued Submit first. If a new edit prevents the answer from being written, reuse that question as the input boundary only for the same conversation and verified page. The binding must match the generated turn, and a saved change must be confined to the input. Keep the model reply as unconfirmed history. Do not claim a successful display, issue another write, or give the draft permission to export anything. An uncertain write stays in reconciliation. Normal reply delivery keeps its existing save confirmation.

A handwritten question and new draft may reach storage together. On interruption before writing the answer, read the original visit once and separate the draft in memory. Require the exact saved heading, question, earlier transcript and ink. Only the composer can use this result. It cannot authorize a deferred answer write or erase ink. A later Submit must still verify the current conversation and preserve the original capture.

## Reading another question

On a return visit, page selection alone can leave the previous answer on screen throughout handwriting recognition. Keep the verified editor connection from opening the conversation just long enough to offer the existing Working… label when recognition starts. Dispatch the provider first. Skip the label if the editor cannot show it. Close the connection when recognition finishes, including on failure, before checking the destination for any new text. The editor also hides the label when the user leaves or edits the page.

New pages retain their existing title behavior. Writer-only operation and typed Submit keep their current paths. On shared storage, offer the label only for a conversation this device can reuse for output. Release the storage locks after sending the request and before offering feedback. The label ends the connection, so use a fresh connection for the required destination check after recognition. Never open a connection just to show progress or wait for the editor to acknowledge it.

## Receiving the first handwritten reply on installed firmware

The editor runs as a private copy named `reader` under the supervisor's session directory. A save check that requires the stock name `xochitl` rejects that same editor after a successful insertion. Accept the copy only as a direct child of this Buddy process under the installed session path, with the original PID and start ticks. Keep existing boot, runtime, notebook, page and visit checks. Stock process discovery stays separate.

The first routed request returns a transcription and machine-readable evidence about the handwriting, selection and intent. Buddy validates the data and owns every displayed label and divider. No model-written header, delimiter or placeholder answer is required. Preserve abstentions and do not retry recognition to repair presentation.

A model returned the full question, circled expression and web preference for a division problem in the Reader-only format while Writer was enabled. The installed notebook can use this format directly. Decode top-level `complete` and `marked-only` readings with the same strict Reader decoder before taking out any Writer fields. Only a complete reading can lead to an answer. A valid marked question with no clear selection keeps its wording and current image for clarification. A mixed reply, extra field, duplicate key or malformed reading cannot select either action. Keep the ordinary interpretation, research policy, enabled-module and page checks. A standalone transcription can only go to Reader.

Use this decoder wherever Buddy asks for routing and transcription together. This includes the resident Qt editor after it opens the adjacent page and the stock notebook path, each with local or shared storage. When a request asks only which action to take, require an explicit route. When Writer is disabled, Reader decodes the raw metadata itself. All paths apply the same question, selection and web-intent checks before requesting an answer.

For an ordinary handwritten question that needs no research or citations, the answer step takes conversational text. The stock notebook and shared editor both accept a bare number such as `4`. Buddy supplies the visible answer label. An empty reply or explicit abstention cannot become an answer. Research results, routing between Reader and Writer, and explicit actions retain their own validation. A transcription cannot double as an answer.

The typed composer makes one request for an ordinary answer. Previously it expected even a number like `8` inside a JSON object, and the simulator wrapped plain replies on the model’s behalf. Pass replies through unchanged. Reserve a standalone object with a `kind` field for routing a draft, a revision, a marked note or a disabled Reader request. Validate that control before acting. A malformed control cannot become note content or an answer. Keep the existing payload, page binding and explicit Save action.

If an attempt fails before writing, the next explicit hold can use the same bound conversation. Only an unclaimed first display may resume on a verified empty page. A saved blank revision must still match. A previously absent scene may have materialized empty. Recheck the destination before writing and leave changed ink untouched.

## Writer drafts from a handwritten page

The gesture opens the conversation before recognition. Once the heading is saved, use the existing RM2 editor to insert the complete request and note directly below it. On reuse, match the older transcript after the insertion point. Use the same byte limits as Reader, including any About line and export status. A keyboard character count cannot decide whether the editor can display this text.

Keep the existing Local revision and Shared publication checks. A changed heading, visit or draft stops the write. Verify the saved page independently before using the draft for a reviewed Save. If the editor cannot represent the exchange, decide on the existing keyboard, receipt or notice path before any input. Never retry an uncertain insertion.

## Local and Shared Writer drafts after Return

Use the same single editor insertion as a Reader answer on the matching RM2. Insert the plain projection of the accepted note below the saved typed question and above older history. Count the complete exchange and transcript against the existing editor limits. Select keyboard output or a short saved-draft notice before dispatch if necessary.

After journal reservation, confirm the original visit and saved question. Local rechecks the generation, conversation, binding, submitted request and generated draft at dispatch. Shared pins its exact Writer publication through the independent save check. Confirm the full text before restoring input for the displayed note. Keep the original Markdown in history for refinement and a separate reviewed Save. A notice supplies no proof of review. An uncertain insertion never authorizes another write.

## First handwritten question on a Shared page

Use the same editor and save watch as the first Shared reply. Once the heading and empty input line are saved, insert the recognized question and optional About line in one edit. Retain the resulting text boundary for the answer or failure notice. The keyboard cursor may still be at the heading.

If recognition wins the race with the heading save, let the model answer immediately. Check the complete exchange against the editor limits before selecting a saved-answer notice. After confirming the heading, insert the exchange once. Match the full live prefix and empty suffix, keep the original Shared claim at dispatch and confirm the save independently. A refused edit leaves the user's draft alone. Do not retype or retry an uncertain edit.

## Reader answers with references

Web citations can add long URLs after the answer has been generated. On a matching RM2 editor, measure the final formatted exchange in UTF-8 bytes, including any About line, question, answer, separators and source links. Allow up to 16,384 bytes for the exchange so Local Undo and Redo can move it as one SDK edit. Include the heading and earlier history in the separate 60,000-byte transcript limit. Apply the same bounds to Local and Shared answers on the original visit. Local delivery on return also checks the exchange before reserving the edit. If only a notice fits, use the existing saved-answer notice and keep the full answer unconfirmed. Preserve the exact links and text. Keep the short answer prompt, draft checks, keyboard limits and existing overflow handling. This requires no additional model request or edit.

## Native edit after a saved Local handwritten question

On the matching installed RM2 Qt preview, use one native SDK edit to append the answer after the verified saved Local handwritten question. Verify the current page, binding, editor visit and exact transcript before editing, including the heading, question and older history. If the resulting transcript exceeds the SDK edit span, select the existing typing path before claiming input or attempting an edit. Use the exchange and transcript limits above and send the exact answer text, including supported Unicode math such as ÷. Do not transliterate. Verify the exact resulting transcript on the same page, then confirm delivery separately from the completed save. Rearm optional typed input only after that save matches. A rejected or uncertain edit supplies no delivery and authorizes no guessed placement, second edit or keyboard retry. Keep the generated answer in history. First-title rendering, other modes and stable packages keep their existing paths. This adds no timer or special registration.

## Show a Local or Shared question on Return

After retaining the submitted turn and verifying that just its draft cleared, use the same guarded editor insert as the answer. Insert the formatted question between the heading separator and unchanged history. Revalidate the accepted conversation and saved scene before sending. Require the editor to match the entire live text and independently confirm the saved question before dispatch. A failed or uncertain insert ends the attempt. It never triggers a second write.

For Shared, claim the submitted turn and original page in the editor’s pre-send callback. Hold that claim through the edit and use the resulting selection for the context read. Enable the next Submit listener only after the exact question save.

Choose keyboard output only when the editor cannot insert the text and the keyboard can reproduce it. For a question that only the editor can insert, use the exact saved text boundary for the answer or a short notice. Counting simulated arrow presses across Unicode text cannot locate that boundary reliably. Keep routing and reply formats unchanged.

## Native answer insertion after a saved Local typed question

Keep the exact generation and ledger heads at answer acceptance. After journal reservation and before sending `InsertText`, recheck both, together with the original editor visit, saved scene, draft boundary, heading and prior history. On the matching installed RM2 Qt editor, insert the exact formatted answer after the saved typed question in one operation. Measure the complete exchange and transcript as above. Preserve Unicode math. Choose the existing keyboard path before input for other editors or over-span replies the keyboard can represent. A rejected or uncertain native edit permits no retry or keyboard fallback. Keep the existing early provisional listener active during the native answer save. It can hear a queued Submit but cannot accept or clear it. Independently read the original saved page before confirming delivery, and promote the listener only when the exact saved result matches its boundary. Use the same exact boundary for a Writer draft or a short failure notice. No new wait or provider action is needed.

## Native question insertion on a reused Local page

On the matching installed RM2 Qt preview, use one native SDK insertion for a Local handwritten question on a conversation with a saved heading. Check the current binding, live editor visit, valid saved revision and exact live transcript, including the unchanged heading, empty input line and earlier history. Insert the exact question and any About text below the empty input and before the earlier history. Before choosing native question insertion, reserve the original 2,048 bytes for a short reply. Check the actual exchange and remaining page space when the answer arrives. Verify the result. The model may run while the question saves. Independently confirm that exact save before appending the answer. For an answer or failure notice, use the exact verified editor boundary. The question insertion supplies no caret position. A rejection or uncertain edit allows no retry or keyboard fallback. Keep the existing keyboard path for other modes and spans exceeding the SDK limit, selected before input. First heading and Writer stay unchanged. This adds no wait, model action or UI.

On first use, the heading still appears before recognition. Check its save once when interpretation finishes. If saved, use the exact heading and empty input line as the prefix, with no history after it. Insert the formatted question even if the virtual keyboard lacks one of its characters. If the heading is still saving, start the answer request immediately. Keep the existing single combined write once that heading is verified. Keep the original page watch for both paths.

## Shared Reader answers under a saved question

On the matching RM2 Qt preview, use one editor insertion beneath the verified question and above older history. A newly inserted page supplies its exact heading and staged question. A reused page supplies both sides of the insertion from its live editor boundary. The typed path uses the cleared transcript and saved question. Hold the Shared output claim through the edit, then verify the saved page independently before confirming delivery. Keep the existing save listener and draft rules. No additional model request or delay is needed.

## A saved Shared answer does not fit the page

Choose the output method before writing. Check keyboard support only when the editor cannot insert the complete answer and the caret position is known. If neither method fits, keep the exact answer in history and use the existing saved-answer notice when it fits on the same verified foreground page owned by this tablet. Append the notice below an already staged question without retyping it, on either a new or reused page. If a fresh page has only the heading or no staged prefix, include the question with the notice when both fit and preserve any verified heading. The notice does not confirm delivery of the answer. If the page or ownership changed, or answer output may have started, keep the saved answer and leave the page alone.

Verify the exact notice scene on disk before enabling Submit. On reopening, require that same scene revision, page binding and current conversation revision, and validate the current editor visit before accepting a fresh explicit Submit. Keep the original source and the exact generated answer in the follow-up context, with delivery still unconfirmed.

For installed Shared native typed submissions, a verified saved-answer notice supplies the next typed input boundary on the same visit. On reopening, require the original binding, current conversation revision and exact saved notice scene before restoring input. Recheck the live visit and draft before accepting Submit. An intervening edit cannot establish an untouched notice baseline. Keep the exact generated answer in context with delivery unconfirmed and carry forward the same source scope, including absence of a source. The notice creates no full-answer delivery receipt and does not retry the prior answer or its output.

## Typed Reader history limits

When preparation explicitly requires a history selection for an installed Local or Shared typed Submit, use the existing guarded failure reply path. Keep the submitted question and full stored history. Display a short fixed explanation that suggests starting a new conversation. Do not send a model request, disclose history or diagnostics, trim or summarize history, or start a conversation automatically. Other preparation failures keep their generic message. Existing history budgets, explicit range behavior, Writer routing, controls and stored records stay as they are.

## Returning after a provider error

For shared handwritten and typed questions, keep the original page and its verified question save together with the failed exchange in the existing return slot. Require the same shared document revision and enabled Reader settings when the user returns. Check the live page and text before insertion. Reuse the shared editor’s saved error handling to restore input after the message saves. The failure is already part of shared history, so displaying it adds no new answer or sync record.

Use the verified bound source capture to determine document memory scope for Shared typed Reader. On the first and later Blank Start questions without a bound source, preserve exact eligible chat history and relevant enabled global memory. The notebook that contains the conversation page supplies no document memory scope.

On shared typed submissions, check the editor before handing the request to the provider. Once the provider has accepted it, a notebook change alone must not discard the failure. A replacement submission still supersedes the earlier one. When the user has left, reuse the saved typed question as it appears, without a handwriting subject line.

If the user leaves a local page after the editor saves a handwritten or typed question and the provider fails, keep the failure in history. Retain a single opportunity per conversation to show the short message during this service run. Use the verified question save, original page binding and latest conversation revision. Consume the opportunity before asking the editor to insert the message below the question. The editor checks the current text including unsaved changes. No visit retries a request or an uncertain edit. A restart keeps history but drops pending notice delivery. Only an exact save can restore the optional input boundary. The exchange remains failed.

For a typed follow-up, use the same message saved with the failed submission. Offer it only when Buddy saw the user leave before an edit began. Keep the older exchanges below the message. Canceling or sending a newer question does not create a pending error.

When a typed Reader request fails, keep the verified notice's input boundary in the existing tablet-local cache. On return, match the notebook, editor, binding, latest failed exchange and saved text. Only the input line may contain new text. Reopening cannot resend the request or promote a failed exchange to completed history.

When a new handwritten question fails on an existing shared page, use the same verified insertion point as a recognized question. Read that boundary before recording the failure, while the saved conversation revision still matches. Only the device that owns the page can write the notice. Preserve unsent drafts and do not type after a page change.

For a handwritten request, keep the same input boundary after the editor confirms a recognition or answer error. Match the displayed message to the recorded failure and the original local capture. A fresh typed message can refer to the image even if recognition produced no text. Exclude failed turns from model history. A new handwritten request takes a fresh capture and uses the verified boundary to preserve prior exchanges.

## Starting a shared conversation by typing

Handle the existing three-finger gesture before the shared Reader interprets the source or checks a queued Writer request. Use the selected notebook's current binding, adjacent binding or native insertion path in that order. Only a new page needs the empty heading. Never rewrite an existing page to recover a missing heading.

Keep the heading receipt local to the tablet that wrote it. Reuse the editor's saved input boundary and check the shared root, binding, page and displayed content when accepting a draft. An empty root alone cannot authorize Submit. A new question has its own text and no inherited image. Keep ordinary answer and notice recovery unchanged.

## Decisions

Capture the source and destination identities once. Carry the same conversation and exchange through recognition, generation and placement. Normal navigation may revoke permission for foreground input. It cannot cancel already accepted model work. Keep explicit cancellation, service failure and source or destination conflicts distinct.

Use a page-addressed writer when the installed backend can update the original destination while another notebook is open. A foreground-only writer preserves the exact unanswered delivery against the original exchange. It must never navigate back, type into the new notebook, or announce delivery before it is confirmed. Keep any output with an uncertain prior effect separate from a write that has never been submitted.

Reader uses a complete generated answer in the next request on its bound conversation even if the last page write is pending or unconfirmed. Match the stored conversation, notebook and page when assembling bounded history. Include the exact answer once in chronological order and retain its separate delivery outcome. For a Local handwritten Reader answer definitively refused by the keyboard, qualify the retained complete answer only when its outcome is failed native output and the separate saved-answer notice identifies that refusal for the same exchange. Use the exact answer as unconfirmed context for a new explicit typed question on the same bound conversation. This context rule adds no source acquisition. Skip the notice in model history. Keep normal history limits and leave the stored answer and outcome intact. Provider failures and other failed text do not qualify. No automatic retry or replay follows. An explicit user correction takes precedence. An unconfirmed save supplies no evidence of a correction or of the current page contents. Reading context leaves delivery unchanged and grants no native permission. This is a narrow exception to the default draft exclusion described in [durable conversation context](../durable-conversation-context/design.md).

A later accepted Submit may arrive while the earlier question is still generating. If the earlier request has not produced an answer, retain its user message without an assistant turn. Preserve both committed user messages, revoke the old response's authority, and use a verified in-flight interruption if supported. Otherwise cancel and join the prior worker and send a fresh request containing both messages in order, with the newer one as the current turn. The installed input owner must deliver the new Submit and its exact committed text while the earlier request is active. Ordinary keys, page movement and unreadable editor state supply no new message.

### Delivery after the user returns

Leaving a Local conversation can cause the editor to save the question after Buddy has already received the answer. Keep the answer in history immediately. If the question was submitted and no answer edit began, keep its original save watch in the running service. Use the existing save event to check the exact staged question, heading and earlier conversation on the original page. Attach the saved revision only while the original binding, question, retained answer and conversation revision are current. A late save supplies evidence for the usual return check. It cannot write to a page or mark the answer delivered.

Keep at most one such watch. A mismatched save, lost watch, superseding request or restart must leave the answer in history without inferring a save. No timer, extra model call or repeated edit is needed.

The installed Reader listens for a change of selected page and checks the current visit once at startup. The optional Submit shortcut controls sending new drafts only. A visit can finish a saved reply without sending a new question or calling the model.

If the user leaves during recognition, the new page may have saved only its permanent heading. Keep the digest from the exact heading save with the original question and binding revisions only when question input has not started. On return to that same unchanged heading, insert the missing exchange in one edit, including the original source description when available. Use the existing reply claim, live text check and save confirmation. A blank page, a heading guessed from appearance or a missing save supplies no evidence.

Match the local page binding, original question revision and [saved scene digest](https://github.com/s116821/ReMarkableBuddies/pull/380). Claim one unwritten reply. Ask the [selected editor](https://github.com/s116821/ReMarkableOpenSDK/pull/92) to insert the answer between that question and the prior conversation. The editor checks the page IDs and all live text, including unsaved edits. It leaves focus and navigation alone. Keep the exact request in the private local operation journal.

A confirmed refusal leaves the reply available for a later visit. An uncertain edit stays claimed for reconciliation. Watch the original page for an exact save, even if the reader opens another notebook. Confirm delivery and update the starting point for the next draft only after that save.

The same rule applies when the reader leaves immediately after the last answer key. Verify the original file and editor session independently of the foreground visit. For a reused shared page, check the saved page order and layout against the selection that authorized the write. Keep any unsent draft out of the answer. If the visit changed, retire the previous input listener and wait for fresh page verification before accepting Submit or a history gesture. Do not query the new notebook for ink from the old question.

For an installed shared typed Reader follow-up that finishes after losing its original foreground visit and before any answer claim, keep only a reference to the verified saved question scene revision, binding and accepted generated reply in the running service. On a fresh visit to that page in the same editor session, reopen current effective Reader preferences and check the exact accepted selection is still current. Verify the saved scene and original placement, then verify the current page and full live editor text, including unsaved edits.

Persist the pending answer claim before sending one native insertion below the saved question. Confirm completion only from exact saved readback and re-arm the optional explicit Submit from that verified boundary. Duplicate visits grant no second insertion. An uncertain write stays in reconciliation without retry. A page visit or stored answer alone grants no permission, and restart does not restore the return reference. Handwritten and standalone delivery use their existing paths.

### Follow the save of a reply submitted on return

The editor may move the old scene aside before saving its replacement. After submitting a stored reply or failure notice on a verified return visit, discard the old snapshot when that scene moves away. Use the existing bounded save watch for the original page and session. Confirm from a fresh read only after a completed save for the same scene, checking exact text, prior history and any unsent draft under the existing ownership rules.

Use this readback for both Local and Shared returns. Keep pre-input checks strict. The watch adds no timer or wait before typing and grants no authority to replay input or broaden page ownership. If the replacement is absent, incomplete or unverifiable, keep delivery unconfirmed. The resident first-heading save already follows this pattern. [Buddy #739](https://github.com/s116821/ReMarkableBuddies/pull/739)

### Recovering a draft after a restart

The installed Reader requires quiet input through the last answer key. After
release, its page observer checks the saved reply against the original editor
session, page and visit. Reader sends no more keys and needs no screenshot.
Like the stock Reader, it excludes only a possible edit below the heading
from the comparison and records the boundary after the answer commits.

One save can contain both the answer and the next draft. Keep the actual file digest as delivery evidence. For each verified local conversation page, cache only the character count and a fingerprint of the conversation without the draft. Include the store generation, owner, page binding and conversation revision in that fingerprint. Replace the entry on the next verified presentation. Keep it out of sync and backups.

On a fresh visit, the count locates a possible edit directly below the heading. Accept it only if removing that span in memory reproduces the fingerprint, including layout, formatting, earlier turns and ink. A missing or stale entry leaves the page alone. A successful Submit changes the conversation revision before clearing, so a lost acknowledgement cannot make the same draft eligible after restart. The native editor supplies a deliberate Submit and clears only the same revision and draft after the user turn is durable. The receiver checks that the original conversation, layout and ink remain intact before requesting an answer. A confirmed Reader reply supplies the next comparison point only when it matches the latest completed turn on that visit. Losing that comparison point never repeats delivery.

If a restart interrupts the clear, the cached transcript can belong to the immediate parent of the current conversation revision. A fresh editor can listen when the exact parent fingerprint matches and the local revision is the receipt for the latest typed user turn. Keep the retained text out of the unsent draft. A new explicit Submit with different text can supersede the outstanding clear only after the replacement is durable. Bind both operation IDs to the staged fingerprint so a restart on either side of the replacement can recover. Never clear or dispatch the old question from recovery.

An editor that still holds an uncertain edit may refuse the subscription until that editor restarts. Respect that refusal. Only superseding an unresolved clear upgrades the local effect journal to format 3. It preserves the original wire reply or missing reply. Older builds cannot read format 3. Keep a compatible build for recovery and never discard the journal to downgrade.

If the editor confirms it preserved a retained draft without removing it, retire that listener and recheck the current local binding once. The owner verifies the transcript and retained turn before listening again. An unchanged Submit leaves the text in place. A different question needs its own Submit and durable receipt. An uncertain removal does not schedule this recheck.

### First answer in a shared notebook

After the last answer key is released, offer the same provisional listener used by the local editor. Keep the offer on its original connection. Compare the complete saved title, question and answer after removing just the new input from a copy of the scene. Retain the digest of the actual file including the draft. The draft remains user input and never becomes part of the answer.

Only the first write to the newly inserted shared page can use this combined save. Verify the original selection, page, binding, conversation revision and pending answer before consuming the offer. A generic local save cannot settle a shared write. A reused page still needs its own visit and page-order checks.

### A typed follow-up while Reader answers handwriting

Start the answer request without waiting for the tablet to save the question. When the existing save watcher sees the exact question, reuse its text and page identity for the optional Submit listener. The listener can show progress on the same connection. The original page can still receive its answer if the listener is unavailable. After storing a generated Shared handwritten answer, check the existing saved-question listener once before claiming page output. Accept an eligible explicit Submit only for the same saved question, live visit, current binding and exact generated answer publication. Keep the answer as unconfirmed context without replaying it or writing over the new submission. Give explicit corrections precedence. Preserve the current deadline, progress, failure and cancellation handling. The listener after answer output remains a separate path.

Before accepting a draft, check the current editor visit and conversation revision as for a typed follow-up. Commit the new question before interrupting the old request. Finish the provider worker and release the original input while retaining the editor connection that owns the draft. The ordinary typed path then confirms the clear and answers once. A page turn alone never submits a draft.

On a shared notebook, use the existing [shared interruption contract](../../specs/conversation-context/spec.md). Only the running handwritten request can associate its own saved question with the current shared selection. Check the original handoff from interpretation to display on the inserted or reused page. A synced question, an idle visit or a Writer Save command cannot take over that request. The replacement goes through the shared editor and preserves the original capture. No second local history is created.

### Submitting a draft in the local preview

After the last key release, the opt-in listener can use the text Buddy just wrote on a new page. On a reused page the save watcher already holds the earlier transcript. Insert the new exchange in memory below the title and its blank input line, ahead of that history. Use the result only to listen. Keep the original insertion text separate for save verification. A queued Submit can proceed only when the saved page produces the same editor boundary. This requires no additional file read, device command or timer.

Typed replies use the same listener between the last key and the saved reply. Build its boundary from the cleared page and the full exchange just written. Only the verified reply can supply the conversation revision for the next Submit. Keep the same connection if the page and its text match. A missing or mismatched confirmation retires the listener without consuming an edit.

While the model is answering a saved typed question, the next draft can change the file revision before the first progress update. Reuse the scene already read for that update. Accept a change confined to the input line for listening only. Keep the original write checks on the answer.

On the ordinary local installed Reader route, the released three-contact Blank Start opens and binds an empty conversation using the existing page rules. Publish the title without creating a turn or calling the model. Once the saved title is verified against the new binding and empty conversation revision, use the title and its separator as the boundary for the existing opt-in editor subscription.

If the title and an exact top edit are saved together, verify the title-only scene by excluding only that edit in memory. Keep the edit in the editor. After a restart, the same verified boundary can recover the unsent text while the local page binding and empty conversation revision still match. Only an explicit Submit from the current editor can commit the first user turn. The existing clear and answer flow then applies.

The ordinary local Reader preview requires the matching Qt editor plugin and an explicit keyboard trial. After verifying a new answer or follow-up on disk, Buddy keeps that transcript boundary in memory. While idle, Buddy subscribes through an authenticated connection to the focused editor on that page. Waiting for the user holds no write lease and has no typing deadline. A page save or a change of focus cannot submit a draft.

At startup and after a saved selection changes, the idle service can recover the boundary for the open conversation. It watches the settings and notebook directories for completed writes and replacements. These events only prompt a fresh check. Buddy reads the scene only for a locally bound conversation and checks the visit and cached fingerprint. It subscribes to the matching page through the live editor, which checks the selected document and page before accepting a draft. A page change can reach Buddy before the old listener closes. Keep that notification until the listener releases the connection. If the two saved records disagree or the active page does not match, the draft stays on the tablet. The next settings or notebook metadata save can prompt a fresh check. No polling timer, model call or write is needed to restore the listener.

For an opt-in keyboard trial, `REMARKABLE_BUDDIES_PREVIEW_SUBMIT=return` maps Return or an input method's newline at the end of the draft to Submit. Leaving it unset keeps the stock Return behavior. The permanent shortcut is undecided.

When the trial is enabled and the editor waits for a question, request the SDK’s temporary **Type below · Return to send** hint beside the title. This uses the existing draft subscription, including a subscription started while the page saves. The pending-answer subscription still requests **Working…**. The editor offers the hint only on an unchanged, writable page with an empty input. A narrow field or existing draft can hide the hint without preventing submission. No instruction enters the notebook, conversation history, model context or undo stack.

On Submit, Buddy checks the original visit under a fresh input guard and saves the exact text with its draft ID. Only then can the editor clear that same draft. If the clear is uncertain, preserve the saved turn and do not submit it again. Buddy reads the saved page and uses file notifications if the edit has yet to reach disk. It needs the unchanged transcript without the draft before it continues.

Once the editor confirms the clear and the saved page matches the original conversation on the same visit, Buddy attempts to type the new exchange immediately below the heading. Keep the input guard acquired on Submit through the last key. Check the editor process before each write and save the session and page identity with the readback. A page change, conflicting edit or failed save can leave a retained turn without confirmed delivery. This reply requires no insertion or navigation.

After the submitted question is confirmed on disk, arm the opt-in Qt editor subscription for that visit while the answer is generating. The editor event supplies the next explicit Submit without a polling timer. Apply the same visit and draft checks before committing the exact text, and clear only the accepted draft. A save alone leaves edits in place.

For the [same-conversation supersession requirement](specs/reader-cancellation-integration/spec.md#requirement-a-later-reader-submit-supersedes-an-unfinished-generation-in-the-same-conversation), committing the second question invalidates the earlier output. Cancel and join Buddy's earlier provider worker, then hand the committed second turn to the outer loop for one replacement request. The handoff reuses the existing turn and draft ID. Joining the local worker establishes local cancellation only. Provider-side cancellation remains unverified.

## Immediate typing after a presentation

For handwritten requests in the local resident service, pass the Writer result's conversation revision to the editor save watcher. The page binding can predate generation, so its earlier revision cannot identify the saved note. Reuse the same check for a draft, clarification or export receipt. Saving these results only makes the input available again. It cannot authorize another export or an Undo.

For a shared note, the device that verified the full draft saves the displayed turn revision in its existing local input cache. Reopening checks the current shared history and the unchanged note on the original page before restoring the input line. A short notice that the full draft is available elsewhere cannot stand in for a reviewed note. The cache contains no note text and never syncs.

Once Buddy releases the last key for a new title or Writer result, use the same read-only save watcher as a finished answer. Carry the exact conversation revision that created the title or authorized the Writer result. A later save may establish an editable starting point only while that revision and page binding still match. A title, draft or notice cannot settle a Reader answer.

For a terminal typed notice, compare the original target's saved content independently of keyboard activity. Keep foreground checks on the intermediate question because Buddy still has keys to send. In both paths, exclude only a separable top edit from the comparison and retain the real file digest.

## Check that a typed draft fits before accepting Submit

The matching RM2 editor can offer up to 4,096 UTF-8 bytes on Return. Before retaining or clearing the draft or superseding a reply, check the exact formatted question against the armed heading and history. Use the editor's 16,384-byte edit and 60,000-byte transcript limits. A question such as `24 ÷ 6` need not fit a simulated keyboard. Check the keyboard map and 512-character limit, including the prefix and newline, only for keyboard input. Reject control keys such as Escape and Backspace on both paths. Apply the same rules to Local and Shared, including queued submissions.

If no output method can reproduce the question, leave the draft editable in its original position. Keep the listener available for a new explicit Submit after an edit. Do not truncate, reword, substitute characters or send the draft automatically. The earlier reply keeps its existing authority and safeguards.

The Shared editor can offer a correction before its previous draft disappears from the saved page. Compare the saved page with the original heading, transcript and ink. If only the draft differs from the offer, discard that offer and keep the original input boundary for a fresh Return. Do not infer which draft is newer. A save alone cannot send either version. An answer that finished during the check still belongs to the original question. Never start a new wait just to look for a queued Return after generation, or reopen a submission already committed to the store.

For a typed conversation, pass the entire accepted request to memory, including a Writer request routed from the same field. Use the 4,096-byte composer limit in both storage modes. A term near the end can decide which fact is relevant. Keep the 2,048-byte limit on separate inspection queries and other inputs. Preserve the document scope, match count, context bytes, source retrieval and model budgets. Never shorten a question or silently omit enabled memory.

## Save continuity before the typed answer request

In Local and Shared, verify the draft clear and the submitted question under the existing deadline. Read a stable scene immediately. If the editor retires it during the acknowledged clear or question keyboard write, wait only for a completed replacement on the same page. Check the editor visit and exact expected text before continuing. Keep pre-input checks strict and use the existing clear and keyboard operations once.

## Failure before sending a typed question

On a shared page, retain the exact submission before clearing the input. Write the question at the top and verify its save before loading conversation history, images or provider settings. Read that context from the selection created by this question’s own page write. Check that the preceding selection is the accepted submission and that the same device still owns the page. A changed selection cannot authorize a reply. Save commands keep their own path.

After Buddy saves a typed question, a request that cannot fit or load required memory gets a short failure message. Use the existing saved notice and return path. Keep preparation failures distinct from model errors and skip the model when preparation fails. A changed submission, lost ownership or cancellation cannot authorize a new message. Only verified page text can restore Submit.

## Continue after a failed typed request

Keep the result of answering separate from the saved text that the editor can use for the next draft. A provider error can leave a verified notice at the top of the original conversation. Reuse that boundary for the opt-in listener on the next idle pass, without waiting for navigation. The error remains a failure and grants no answer or Undo receipt. A missing or changed save, newer question or failed service cannot arm this path.

## Correcting handwriting in a new message

If Buddy can read a marked question but needs clarification, ask the user to rephrase it. Avoid directing them to edit the original or promising a shortcut on devices where it is off. In a shared notebook with Submit enabled, reuse the saved notice and its input line. Match the original question, the clarification immediately after it and the failure record for that reply. Reopening requires the same saved text and current conversation revision. Include the handwritten question and original image in the next request. Leave the canned reply out of model history. A missed selection with no readable question still supplies only the image.

For an explicitly confirmed message, save the first shared example through the running Reader's storage session. Use the message's original operation and time on retry. Release the catalog lock before checking Drive, then verify the document and settings again before saving. The existing worker registers the example for other images. This storage path adds no gesture and does not interpret Submit as consent.

For a readable follow-up with a missing selection, use the same verified local binding and saved history as an ordinary handwritten follow-up. Insert the question and clarification together above the old exchanges. After the editor confirms the exact save, use the same input line for Submit during this visit and on return.

For another question from the source page, use the existing bounded history. Label only earlier turns tied to their own original capture. Where the answer uses a frozen evidence record, identify those turns by sequence in the model instructions so the record stays byte-for-byte intact. An explicit clarification takes precedence whether or not the previous answer has finished saving. Keep independent transcription limited to the current ink.

Build the handwriting labels for follow-ups from the same conversation snapshot as the text. For Writer, match the original page capture to its owner. When an ordinary note uses a separate preparation turn, require the request’s own normalized source and the matching capture from that exchange and document. Carry only turn identifiers through text-only history. Reuse the existing model input label without changing stored turns, fetching an image or enrolling an example.

Use the same model history format for new notes as for typed revisions. Pass the input labels from the existing context read and mark only turns in the supplied history. Give a later explicit correction priority over the earlier reading, including when the latest message just asks for a note. Omit preparation, failure and cancellation records from the Shared page request. Keep the verbatim messages in order and leave delivery receipts in storage.

For whole notebooks, keep the stored history digest and admission rules independent of the model input labels. Freeze the projected history before calculating the map and final prompt digests. A handwriting label alone cannot admit a pending answer or authorize any change to a prior plan.

Use ordinary Submit for a message such as “Actually, I meant blue, not glue.” Keep the submitted words in their own turn, answer them in context and show the exchange at the top. Leave the earlier interpretation and reply intact. Never subscribe to edits of displayed history to collect corrections.

Use the capture's original user turn, source record and conversation to identify handwriting. A typed message can inherit an image for context without becoming handwritten. Keep learning separate from answering. Pass only an explicit, unambiguous correction and the matching original to the [handwriting receiver](../transcribe-with-confirmed-handwriting-context/runtime-integration-contract.md#correcting-a-saved-reader-question-on-its-conversation-page). An unresolved reference or a disabled profile must leave the reply path available.

## Handwritten questions on an existing shared page

Open the bound neighbor before recognition. For a new Reader question, use the verified heading and current saved page as the insertion point and baseline. Keep the composer and older exchanges intact. Claim the new question before writing it, then claim the answer against the save containing that question. Confirm the combined insertion on the same visit before recording delivery. A generated answer in history alone cannot confirm what the user sees.

A return to uncertain prior output remains context only. Reuse neither a fresh-page claim nor the first heading. Blank Start and Writer keep their separate behavior.

## Returning after the tablet editor restarts

The page binding records the editor that created the conversation. A later typed question belongs to the editor in which the user pressed Return. Recheck the device's local record of the saved heading, last completed Reader exchange or Reader error message against the selected history, page placement and current transcript. Exclude only the unsent input line. Without this record a different editor cannot pick up the conversation from history alone.

Keep the original binding unchanged. Use the fresh editor session for the new question, its answer and exact save confirmation. A deferred reply can follow a later visit within that session only. A new session cannot inherit an earlier Submit, a deferred write, a handwriting request or permission to export a note.

## Reopening a full Shared Writer note

Use the saved page boundary to distinguish a complete note from a short receipt or a Reader answer. Check the same tablet actor, profile, conversation, adjacent page, latest draft revision and original transcript. Allow only the text in the input line to differ. This check can also recover the note below the feedback from a previous Save. Keep an unsent edit separate from the note.

Only a fresh Submit in the current editor can request a revision. For Save, match the cleared page to that same submission before preparing the export from the retained Markdown. Opening a page grants no permission to retry an earlier export. Preserve the existing destination, correlation and duplicate-operation checks.

## Verification

Start a question in A and open B while the model is working. Verify B stays visible and unchanged, then return to A and read the answer once in the original exchange. Check that reopening A used the saved reply. A writer that supports updates by page ID can also demonstrate delivery while B is still open.
