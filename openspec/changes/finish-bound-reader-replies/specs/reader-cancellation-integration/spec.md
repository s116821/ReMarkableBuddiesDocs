## RENAMED Requirements

- FROM: `### Requirement: Reader ownership loss cancels provider wait`
- TO: `### Requirement: A Reader request belongs to its original conversation page`

## MODIFIED Requirements

### Requirement: A Reader request belongs to its original conversation page

Reader SHALL keep an accepted question bound to its captured source, original notebook, conversation page and exchange. Changing the foreground notebook or returning to My files SHALL allow the bound model request to finish. The answer SHALL be delivered only to that destination. A foreground-only backend SHALL keep the exact answer available for delivery when it cannot address the original page, without reopening the notebook, typing into another page, or claiming a successful page write. An explicitly canceled request or invalidated source capture SHALL use the existing cooperative cancellation path.

#### Scenario: A typed question fails while the user writes the next message

- **WHEN** a Local or Shared typed question is saved and the provider fails while a new draft occupies the input
- **THEN** Buddy SHALL keep the draft editable and accept an explicit Submit against the same verified question, page and history without writing over the draft
- **AND** Buddy SHALL NOT retry the failed request, record a successful display or reuse the input boundary after unrelated edits.

#### Scenario: Reopen a Shared clarification

- **WHEN** Buddy has saved a clarification such as asking which draft to export and the same Shared page is reopened
- **THEN** Buddy SHALL accept a new message above the verified transcript only while the same local request and binding remain current
- **AND** the saved clarification SHALL NOT authorize a Save or export.

#### Scenario: The installed editor saves the routed Reader response

- **WHEN** the routed recognition result supplies the handwritten question and selection as structured data
- **THEN** Buddy SHALL format the question itself without requiring a model-written header, divider or placeholder answer
- **AND** it SHALL use a plain-text answer for ordinary handwritten conversation without research or citation requirements
- **AND** it SHALL preserve explicit abstention and refuse ambiguous or incomplete input
- **AND** delivery of an answer or clarification SHALL recognize the already admitted editor copy using its session path, supervisor parent, PID and start ticks, with the existing page and visit checks intact

#### Scenario: A complete handwritten reading arrives without the outer Reader label

- **WHEN** the installed local or shared notebook receives a complete Reader-only transcription while Writer is available
- **THEN** Buddy SHALL validate the question, selection and web preference as it would for a labeled reading and use it only for Reader, without a second recognition request
- **AND** a standalone reading mixed with a routing label, Writer instruction, guidance or answer SHALL NOT be accepted as a complete transcription or cause a Writer action
- **AND** the same Reader enablement, research and destination checks SHALL apply

#### Scenario: A marked question arrives without the outer Reader label or a clear selection

- **WHEN** Reader is enabled and the local or shared notebook receives a valid standalone `marked-only` reading
- **THEN** Buddy SHALL keep the exact question and its current image for the follow-up and ask for clarification without another recognition request or an answer call
- **AND** it SHALL apply the same checks as for a labeled reading and reject mixed Writer controls

#### Scenario: Follow up by typing with Writer available

- **WHEN** a user submits an ordinary question from a local or shared Buddy conversation
- **THEN** Reader SHALL accept the model’s plain answer or clarification in the same call without requiring a heading or JSON wrapper
- **AND** Buddy SHALL format the exchange and keep the submitted text and answer on the original conversation
- **AND** only a valid routing control may select a Writer operation. An invalid control SHALL NOT be displayed as an answer or initiate a draft, revision or export.

#### Scenario: The editor can insert a question the keyboard cannot type

- **WHEN** the matching RM2 editor offers a valid Local or Shared draft of at most 4,096 UTF-8 bytes and the formatted question fits the 16,384-byte edit and 60,000-byte transcript limits
- **THEN** Buddy SHALL accept the exact draft even if it contains `÷`, curly punctuation or more than 512 characters. It SHALL verify the saved question before appending a reply or notice below it.
- **AND** Buddy SHALL NOT navigate by guessing the number of keystrokes across that text or retry an uncertain edit.

#### Scenario: The installed RM2 cannot display the submitted typed question exactly

- **WHEN** a Local or Shared draft exceeds the Submit limit, contains an unsafe control key, or neither the matching editor nor the stock keyboard can write the exact formatted question
- **THEN** Buddy SHALL refuse that submission before retaining the turn, clearing the draft, sending it to a model or interrupting a pending reply
- **AND** Buddy SHALL keep the draft editable on the original page and the existing listener available for a fresh explicit Submit after an edit
- **AND** Buddy SHALL NOT automatically truncate, rewrite, substitute characters or resubmit the draft.

#### Scenario: Return arrives while the saved Shared draft differs

- **WHEN** a fresh Return offers different text from the saved draft on the same verified Shared page and only the input area has changed
- **THEN** Buddy SHALL leave the draft editable, reject the offer without clearing or retaining it and keep the original question available for the next explicit Return
- **AND** a pending answer SHALL continue. If generation has finished, Buddy SHALL preserve that answer without replacing the draft or starting another wait to check for queued input.
- **AND** changed history, ink, page ownership or visit SHALL NOT qualify. Buddy SHALL NOT replay an offer or submit a turn a second time after retention.

#### Scenario: Retry after a failed first display

- **WHEN** a new hold reaches the same bound page after an earlier failure before the first write
- **THEN** Buddy SHALL reuse the page for its first display if the original binding is unclaimed and the page is still verifiably blank
- **AND** it SHALL preserve intervening edits, avoid duplicate insertion and never replay a claimed write

#### Scenario: Open notebook B while the answer for A is pending

- **WHEN** a question started in notebook A has a bound conversation page and the user opens B before the provider responds
- **THEN** the answer remains associated with the same exchange in A, ordinary navigation does not start another provider request, and B stays visible and unchanged.

#### Scenario: The original conversation page was deleted or independently edited

- **WHEN** an answer arrives for a destination that was deleted or changed incompatibly
- **THEN** Buddy retains the answer with its original exchange, preserves the user's edits, and does not substitute the currently displayed page or a neighboring page.

#### Scenario: Leave immediately after submitting a typed follow-up

- **WHEN** the composer has saved the user's follow-up in conversation A and the user opens notebook B before the provider call or its reply
- **THEN** Reader answers that saved turn once, keeps both turns attached to A's conversation page, and leaves B visible and unchanged.

#### Scenario: Return to the original conversation before its typed reply arrives

- **WHEN** the user returns to A and the writer can verify the original page and unchanged question on this visit
- **THEN** Reader places the reply once on A using the current visit, without another provider request.

#### Scenario: Continue the conversation after its reply was saved while away

- **WHEN** Reader saved an answer for A while B was open and the user types a follow-up in A's bound conversation
- **THEN** Reader includes that answer once in A's history within the usual context limits. B's requests cannot use it. Reading the answer for context preserves its pending page-delivery state.

#### Scenario: The original page saves after the user switches notebooks

- **WHEN** the stock 3.29 writer has finished typing the reply into A's bound conversation page and the stock app saves that page after the user opens B
- **THEN** Reader SHALL record delivery once only after read-only verification of the exact saved reply on A's original page and exchange, preserving earlier content
- **AND** verification sends no further keys, changes no focus, and starts no model request
- **AND** an incomplete, conflicting, or unverifiable save leaves delivery unconfirmed.

#### Scenario: A touch leaves the Local or Shared handwritten question unchanged

- **WHEN** input interrupts delivery before the first answer edit and the same saved handwritten question is still open
- **THEN** Buddy SHALL check the retained answer once against that page before listening for the next Submit, without waiting for a page turn or repeating the model request
- **AND** an unsent draft SHALL survive. A confirmed refusal before editing SHALL allow Return on the verified question against the current conversation revision.
- **AND** an uncertain write SHALL stay in reconciliation.

#### Scenario: The Shared question first saves during a page change

- **WHEN** the editor saves the original handwritten question as focus changes and the answer is ready without an attempted edit
- **THEN** Shared Reader SHALL check the original page once at handoff for the exact saved question even if the save event has already been consumed
- **AND** it SHALL NOT type on the newly opened page, wait for another save or issue another model request.

#### Scenario: Shared editor refuses the answer before editing

- **WHEN** the same Shared generation and saved question are current and the editor explicitly rejects the answer before changing text
- **THEN** Buddy SHALL record no effect for that operation, retain the generated answer as unshown context and allow Return on the original question with the user's draft intact
- **AND** it SHALL NOT infer a refusal from an interrupted connection or retry the answer from history.

#### Scenario: Return after the reply has finished

- **WHEN** the user returns to A after Reader saved its reply while B was open, and the adapter verifies the current visit and unchanged destination
- **THEN** Reader delivers the saved reply once to the original exchange using the current visit, without another model call or user action. A duplicate notification has no effect. An unverified destination, incompatible edit or uncertain prior write leaves the reply pending or in reconciliation.

#### Scenario: The Local question saves after the answer arrives while away

- **WHEN** the installed Local Reader has submitted the handwritten question, lost the foreground and retained the answer before any answer edit or confirmation of the question save
- **THEN** the original save watch MAY attach proof of the exact question save to that same answer while the original binding, conversation, question and answer revisions remain current
- **AND** only a verified visit to the matching unchanged page SHALL allow the usual one-time delivery. The save alone SHALL NOT send input, call the model or mark delivery complete.
- **AND** a changed scene, uncertain prior edit or superseded turn SHALL NOT gain permission to write from a late save

#### Scenario: The editor replaces the saved scene after a reply is written on return

- **WHEN** the installed Local or Shared editor has received a stored reply or failure notice on its original conversation page on return and moves aside the old scene before writing the replacement
- **THEN** Buddy SHALL discard the old snapshot and use its existing save watch until a completed same-page save can be checked against the original session, exact reply text, prior history and any unsent draft
- **AND** Buddy SHALL keep pre-input checks strict. An absent, incomplete or unverifiable replacement SHALL leave delivery unconfirmed and authorize no replay, extra timer or write to another page.

#### Scenario: Return to a handwritten or typed question after a local provider failure

- **WHEN** the editor saved the handwritten question or typed follow-up on the local conversation page, the user left before the provider failed and returns during the same service run
- **THEN** Buddy SHALL offer the saved error once below the question on the unchanged original page, without another model call, focus change or edit to any other page
- **AND** the message SHALL precede all earlier exchanges and preserve them unchanged
- **AND** missing save evidence, changed text, cancellation, a superseding exchange or an uncertain write SHALL NOT cause another insertion
- **AND** a confirmed save SHALL allow a fresh explicit submission while the original exchange remains failed

#### Scenario: Show a shared typed question before reading its original image

- **WHEN** Buddy accepts a new typed message in the shared conversation and the editor confirms the input was cleared
- **THEN** Buddy SHALL write the exact question above earlier exchanges and verify its save before loading answer history, original images or model credentials
- **AND** the context read SHALL use the same tablet’s page write immediately following that submission, with the same conversation, question and page binding
- **AND** a failed read or unavailable credential SHALL follow the saved-question failure path only while that question and page are still current

#### Scenario: The scene is replaced while an accepted typed Submit is being saved

- **WHEN** the installed Local or Shared editor retires the old scene during the accepted draft clear or submitted question write
- **THEN** Buddy SHALL await a completed replacement for the same page within the existing deadline without repeating the clear or keys. A stable scene SHALL remain eligible for immediate verification
- **AND** Buddy SHALL retain strict pre-input checks and verify the current visit and exact expected saved text before continuing. A changed visit or incompatible text SHALL prevent progression.

#### Scenario: Buddy cannot prepare a saved typed follow-up

- **WHEN** the typed question is saved on a local or shared conversation page and its required context is unavailable or too large to send
- **THEN** Buddy SHALL retain a failed request and offer one short explanation under that question without calling the model
- **AND** Buddy SHALL restore enabled Submit after verifying the saved message on the original page, including on return during the same run
- **AND** a replacement submission, cancellation, changed page or lost ownership SHALL NOT grant a write to a different question or trigger a retry

#### Scenario: A typed Reader question reaches the history selection limit

- **WHEN** an installed Local or Shared typed Reader question is saved and preparation returns an explicit history selection refusal
- **THEN** Buddy SHALL preserve the question and full existing history, make no model request, and show a fixed short reply on the verified conversation suggesting the user start a new conversation.
- **AND** Buddy SHALL preserve the normal failure-reply guards and keep history and diagnostics out of the message. It SHALL NOT silently trim or summarize the history or start another conversation automatically. Other preparation failures SHALL keep the generic reply.

#### Scenario: A complete Reader answer with sources exceeds the keyboard limit

- **WHEN** the matching RM2 editor can insert a Local or Shared Reader answer during the original visit and the final text including references exceeds 512 characters
- **THEN** Buddy SHALL admit the exact answer if the complete new exchange including any About line, question and separators fits 16,384 UTF-8 bytes and the full transcript fits 60,000 UTF-8 bytes. Local Undo and Redo SHALL retain the complete exchange as a single edit.
- **AND** Buddy SHALL preserve its existing keyboard and draft limits. If the exchange cannot fit, Buddy SHALL preserve the generated answer and use existing overflow handling without cutting a reference or starting a second write.

#### Scenario: A Local answer is ready when the user returns

- **WHEN** the unchanged original Local page can receive the answer after a visit change
- **THEN** Buddy SHALL apply the same exchange and transcript limits before claiming a write. If only the saved-answer notice fits, Buddy SHALL write that notice once, preserve the answer in history and leave answer delivery unconfirmed.
- **AND** if neither fits, Buddy SHALL leave the page unchanged.

#### Scenario: The Shared Reader inserts the first question below the heading

- **WHEN** the installed RM2 editor can insert the recognized question on the original Shared page with a confirmed heading and empty input line
- **THEN** Buddy SHALL insert the formatted question and any fitting About line once, preserving symbols outside the keyboard map. It SHALL confirm the question save before inserting an answer or failure notice at that same boundary.
- **AND** if the heading is still saving when recognition finishes, Buddy SHALL let the model answer without waiting and use one edit for the fitting exchange once the heading is confirmed.
- **AND** the original page, visit, Shared claim and full live text SHALL match at dispatch. A rejected or uncertain edit SHALL NOT trigger a second write or keyboard retry.

#### Scenario: The Shared Reader displays an exact answer under the saved question

- **WHEN** the matching installed RM2 Qt editor has saved a handwritten or typed question on the bound Shared page and the formatted exchange fits 16,384 UTF-8 bytes and the complete transcript fits 60,000 UTF-8 bytes
- **THEN** Buddy SHALL use one native insertion beneath the question, even for characters outside the keyboard map. It SHALL preserve the heading, empty input, ink and earlier history on new and reused pages.
- **AND** the original visit, saved revision, live text on both sides and Shared ownership SHALL still match at dispatch. A rejected or uncertain insertion SHALL NOT cause a retry or keyboard fallback.
- **AND** Buddy SHALL confirm delivery only from independent exact saved readback on the original page. A pending save SHALL NOT allow another Submit to clear a draft.

#### Scenario: The installed Shared Reader cannot display the complete saved answer

- **WHEN** the installed Shared Reader has generated a reply to a handwritten question and determines before output that neither the eligible editor nor the keyboard can reproduce the complete answer
- **THEN** Buddy SHALL retain the exact generated reply and show the existing saved-answer notice only on the same verified foreground conversation page owned by this tablet
- **AND** Buddy SHALL append the notice beneath an already staged question without retyping it on a new or reused page. On a fresh page without a staged question, it SHALL preserve any existing heading and include the question when it fits with the notice
- **AND** the notice SHALL NOT confirm delivery of the generated reply or replace its text. A lost or changed page, lost ownership or potentially started answer write SHALL NOT authorize fallback or retry.

#### Scenario: Submit a follow-up after the saved-answer notice

- **WHEN** the exact notice has been verified on disk, including when the user reopens the same bound page with that saved scene and the same current conversation revision
- **THEN** Buddy SHALL allow a new explicit typed Submit on the verified editor visit and use the original source and exact generated answer with delivery unconfirmed
- **AND** a pending save or stale scene, binding, conversation revision or visit SHALL NOT authorize Submit from that notice.

#### Scenario: Continue after a saved-answer notice for a Shared typed question

- **WHEN** the installed Shared native editor verifies the exact saved-answer notice under its typed question on the original page, or reopens that page with the same binding, current conversation revision and saved notice scene
- **THEN** Buddy SHALL restore the boundary for a new explicit typed Submit and verify the current editor visit and draft. A changed scene or intervening edit SHALL NOT establish the original notice as an untouched baseline.
- **AND** the next question SHALL use the same source scope and the exact full generated answer with delivery unconfirmed. Buddy SHALL NOT retarget the source or page, retry the previous answer or its output, or record full-answer delivery from the notice.

#### Scenario: Return to a shared handwritten or typed question after a provider failure

- **WHEN** this tablet confirmed the shared handwritten or typed question was saved, the user left before the provider failed and returns to that page in the same service run
- **THEN** Reader SHALL offer the saved error once beneath the unchanged question while this tablet owns the binding and the failed exchange remains current
- **AND** Reader SHALL preserve other pages, avoid repeating the model call and allow another submission after the message saves
- **AND** a changed selection, changed page, canceled request or uncertain insertion SHALL NOT authorize a write or retry

#### Scenario: Return to a finished shared typed reply in the same service run

- **WHEN** an accepted installed shared typed Reader reply finishes after its foreground visit is lost and before an answer claim, and the user returns to the original page in the same editor session
- **THEN** Reader SHALL use only its running-service reference to the verified saved question scene revision, original binding and accepted generated reply. It SHALL freshly admit current effective Reader settings and the exact selected winner, and verify the original placement, unchanged saved scene and current live editor text before writing
- **AND** Reader SHALL persist a pending claim before one native insertion below the original question, confirm completion only from exact saved readback and re-arm optional explicit Submit from that boundary
- **AND** a changed or unverified destination, superseded selection, disabled Reader, duplicate notification or restart SHALL grant no new write. Reader SHALL preserve uncertain output for reconciliation without retry and SHALL NOT redirect the reply, rerun the model or treat stored history alone as approval.

#### Scenario: Leave after the first heading but before the question

- **WHEN** a new local handwritten conversation has saved its permanent heading, the user leaves before question input starts, and the answer finishes while away
- **THEN** on return to the same bound page with the unchanged verified heading, Reader SHALL insert the missing question and answer once below it, without a second heading, hold or model call
- **AND** changed content, absent evidence or uncertain input SHALL NOT authorize insertion

#### Scenario: Explicit cancellation

- **WHEN** the request is explicitly canceled during recognition or answer generation
- **THEN** Reader records the cancellation, stops and joins the provider worker, preserves the captured request and any verified interpretation, and discards late responses without starting another request.

#### Scenario: The service or session owning the request is lost

- **WHEN** the request guard detects loss of the owning service or session while the provider is withholding its recognition or answer response
- **THEN** Reader cancels and joins the provider worker and returns while the response is still withheld. It records the cancellation, preserves the source and any verified interpretation, and publishes neither a preliminary nor a late answer.

#### Scenario: A Shared Reader loses its session during a handwritten request

- **WHEN** the owning session ends during recognition or answer generation and the original document, selection and settings still match
- **THEN** Shared history SHALL retain the captured input, any verified question and a canceled outcome without another page write
- **AND** a late result SHALL NOT become an answer in history or in subsequent model context
- **AND** leaving the page or accepting a replacement message SHALL NOT be treated as session loss

#### Scenario: A Shared Reader loses its session after typed Submit

- **WHEN** the session ends after sending a typed question to the model and the original request and settings still apply
- **THEN** Reader SHALL keep that question and its canceled outcome in Shared history without typing a notice or accepting a late answer

#### Scenario: Reopen a Local conversation after a canceled typed answer

- **WHEN** Buddy verifies a typed question on the original page, records the cancellation during generation and later reopens the same page
- **THEN** Buddy SHALL accept a new explicit Submit above that question without retrying the canceled turn, using it as answer context or writing a notice
- **AND** a changed transcript, page binding or conversation revision SHALL invalidate the saved input boundary

#### Scenario: Continue from the saved question after session loss

- **WHEN** a user reopens the same Shared page with the verified typed question still visible after session loss
- **THEN** Buddy SHALL accept a fresh explicit Submit above that question without replaying the canceled request or including the canceled exchange in model context
- **AND** a changed transcript, page binding or conversation revision SHALL invalidate the previous input boundary
- **AND** a conversation started with a typed question alone SHALL retain its original blank chat memory scope

#### Scenario: Unidentified source at submission

- **WHEN** Buddy cannot identify the source notebook and page at the gesture or Submit, or cannot confirm the destination for that question
- **THEN** Buddy starts no provider request or further page write. Any page operation already submitted stays in the existing recovery process.

## ADDED Requirements

#### Scenario: Ask another handwritten question from the same shared source page

- **GIVEN** the source has an adjacent bound conversation page with a verified earlier exchange
- **WHEN** the user asks another handwritten question from the source
- **THEN** Reader SHALL open that conversation before recognition and insert the new exchange below its heading and above the earlier exchange
- **AND** Reader SHALL preserve the earlier exchange and use the same conversation and page without adding a heading or another page
- **AND** Reader SHALL confirm delivery only from the saved insertion at the original destination, independently of storing the answer in history

### Requirement: Start a shared conversation without a handwritten question

The installed shared notebook editor SHALL handle the released three-finger Blank Start independently of handwritten requests. It SHALL reuse the current or adjacent matching conversation or insert a new conversation directly after the source. Opening or saving the page SHALL NOT submit a turn, call a model or consume a queued Writer request.

#### Scenario: Open an empty conversation before another notebook page

- **WHEN** the user requests Blank Start on an eligible shared notebook page with an ordinary neighbor
- **THEN** Buddy inserts a conversation page between them, displays only its heading and empty input, and preserves the neighbor.
- **AND** repeating the gesture on the source or the conversation reuses the same page without rewriting it.

#### Scenario: Send the first typed question

- **WHEN** the user explicitly submits the first draft on that verified empty conversation with the editor shortcut enabled
- **THEN** Buddy retains the exact text once and answers it on that page without assuming the neighboring handwriting is the question.
- **AND** a saved draft can be reopened without sending it. A changed heading, binding or conversation revision invalidates the original input boundary.

#### Scenario: Shared typed Reader submits without a bound source

- **WHEN** the user explicitly submits the first or a later typed question in a Shared Blank Start conversation without a verified bound source capture
- **THEN** Buddy SHALL preserve exact eligible chat history and may use relevant enabled global memory. It SHALL neither query nor expose document-only memory from the notebook containing the conversation page.
- **AND** a question with a verified bound source capture keeps its existing eligibility for memory scoped to that source document.

### Requirement: A bound Reader follow-up can use a generated answer before delivery is confirmed

The ordinary Reader follow-up SHALL include a prior complete generated Reader answer for the same bound conversation in its bounded model history even when delivery is pending or unconfirmed. It SHALL include the exact text once in ledger order and identify its current delivery outcome. An explicit user correction SHALL take precedence over the earlier answer. Reading this context SHALL leave the delivery state, saved page, and any independently edited content untouched. A question without a complete generated answer SHALL NOT acquire an inferred assistant turn.

#### Scenario: The matching RM2 Qt preview appends a Local answer after its saved handwritten question

- **WHEN** the installed matching RM2 Qt preview has a generated Local Reader answer and verifies the saved handwritten question, exact transcript, current binding and editor visit on the original conversation page, and the resulting transcript fits the SDK edit span
- **THEN** Buddy SHALL submit one native SDK edit within the exchange and transcript bounds, preserving exact answer text and all earlier transcript text, including the heading, question and older history.
- **AND** Buddy SHALL verify the exact resulting transcript, then independently confirm the completed save on the same page before recording delivery or rearming optional typed input.
- **AND** a rejection or uncertain edit SHALL leave the generated answer in history without guessing, transliterating, retrying with keyboard input or submitting a second edit. The first heading and other modes retain their existing output paths.

#### Scenario: Return adds a Local or Shared typed question above earlier messages

- **WHEN** the matching RM2 Qt editor has accepted an eligible Local or Shared draft and Buddy has retained the turn and verified its exact clear
- **THEN** Buddy SHALL insert the formatted question once between the heading separator and older history if the resulting transcript fits the 60,000-byte SDK span. The original page, visit, live transcript, saved revision and accepted conversation heads SHALL match at send.
- **AND** Shared SHALL claim the original submitted turn at dispatch and hold that claim through the editor reply. The next listener SHALL wait for the exact saved question.
- **AND** Buddy SHALL verify the saved question and preservation of older text and ink before dispatch. A refusal or uncertain result SHALL NOT cause another insertion or a keyboard retry.
- **AND** for other editors or longer transcripts Buddy MAY choose the keyboard path before input only when the exact question fits its keyboard map and 512-character limit. Any subsequent keyboard output after a native question SHALL position itself after the verified question independently of the editor caret.

#### Scenario: The matching RM2 Qt editor inserts a Local typed Reader answer

- **WHEN** a Local typed Reader answer is accepted on the matching installed RM2 Qt editor, the verified typed question is saved on the original page, and the formatted exchange and full transcript fit the 16,384-byte and 60,000-byte UTF-8 bounds respectively
- **THEN** Buddy SHALL preserve the exact accepted generation and ledger heads and revalidate them after journal reservation and before sending one native `InsertText` below the saved question. The original visit, saved scene, draft boundary, heading and earlier history SHALL still match. The insertion SHALL preserve exact Unicode text.
- **AND** Buddy SHALL keep the existing optional provisional listener during the save. It MAY receive a queued Submit but SHALL NOT accept or clear it. Buddy SHALL independently verify the exact save on the original page before confirming delivery, and SHALL promote the listener only after the saved boundary matches.
- **AND** other editors and over-span replies MAY use the existing keyboard path when representable, chosen before attempting input. A rejected or uncertain native edit SHALL NOT authorize retry or fallback.

#### Scenario: A long Local handwritten question fits the editor

- **WHEN** the recognized question on a first or reused Local page exceeds the keyboard limit after formatting
- **THEN** Buddy SHALL insert it with the About line if the edit fits 16,384 UTF-8 bytes and the resulting transcript fits 60,000 bytes with 2,048 bytes reserved for a reply. If only the question fits, it SHALL omit the optional About line.
- **AND** if the heading saves during the request and the provider fails, Buddy SHALL insert the fitting question and failure message together below the verified heading. It SHALL preserve any new draft and never retry a rejected or uncertain edit.

#### Scenario: A first Local question follows the saved heading

- **WHEN** the matching installed RM2 Qt preview finishes interpreting handwriting after the exact first heading and empty input line have saved on the original Local page
- **THEN** Buddy SHALL use one native insertion for the bounded question and optional About line below the heading, even for characters unavailable to the keyboard. The original page, visit and exact live transcript with no earlier history SHALL still match.
- **AND** Buddy SHALL keep the original save watch and verify the question before appending the answer or failure message. An uncertain or rejected edit SHALL NOT trigger retyping.
- **AND** if the heading is still saving at interpretation, Buddy SHALL start the answer request without waiting and may insert the combined exchange once the exact heading is confirmed.

#### Scenario: A reused Local conversation receives a handwritten question in one native insertion

- **WHEN** the matching installed RM2 Qt preview reopens the bound Local conversation with older history and verifies its current editor visit, valid saved revision and exact live transcript, including the heading and empty input boundary, and the resulting transcript fits the SDK span with the original 2,048-byte reserve for a short reply
- **THEN** Buddy SHALL insert the exact question and any About text with one native SDK operation below the unchanged heading and empty input and above the unchanged earlier history.
- **AND** Buddy SHALL verify the exact resulting transcript and independently confirm its save on that page before appending the answer. Model dispatch may proceed while the question saves. Any answer or failure notice SHALL use the exact verified editor boundary without assuming the question insertion moved the caret. A rejected or uncertain edit SHALL NOT authorize a retry or keyboard fallback.
- **AND** spans outside the SDK limit and other modes retain the existing keyboard path, selected before input. First headings and Writer retain their existing behavior.

#### Scenario: Continue after a definitive keyboard refusal of a Local handwritten answer

- **WHEN** the user explicitly submits a new typed reply in the same bound Local Reader conversation after a complete generated answer to a handwritten question was retained with a native output failure and its separate saved-answer notice identifies a definitive keyboard refusal
- **THEN** Buddy SHALL use that exact answer once as context with delivery unconfirmed, within the existing history budget. The notice SHALL stay out of model history.
- **AND** Buddy SHALL preserve stored history and the original outcome, with no replay or automatic retry. Provider failures and arbitrary failed text SHALL NOT qualify as generated answers.

#### Scenario: The answer is generated and the tablet save is pending

- **WHEN** Buddy generated 4 for a question and the user submits “double that” in the same conversation before the page save is confirmed
- **THEN** the model receives the original question and exact answer once, followed by the new user request, and the original answer remains unconfirmed on the tablet.

#### Scenario: Submit above a new answer while its page save is outstanding

- **WHEN** the ordinary local Reader has released the last key on a newly inserted conversation page, the shortcut is enabled and the complete page save is still outstanding at idle
- **THEN** Buddy SHALL offer the existing draft listener for that page and exact displayed text without waiting for a file change
- **AND** an explicit Submit may wait on that connection, but Buddy SHALL NOT clear, retain or dispatch the edit until the verified save supplies the same draft boundary
- **AND** a partial save, navigation, mismatched text or replacement gesture SHALL NOT authorize a new turn
- **AND** if the early listener refuses the edit, Buddy SHALL keep the verified page available for an ordinary post-save Submit without replaying the refused edit

#### Scenario: Submit while the first shared answer is saving

- **WHEN** the shortcut is enabled and the first handwritten answer on a new shared conversation page finishes typing
- **THEN** Buddy SHALL listen for the next explicit Submit after the last key release, without waiting for the file save
- **AND** Buddy SHALL accept a save containing the complete expected exchange plus a draft only on the input line, retaining the actual file revision and excluding the draft from the answer
- **AND** a partial exchange, different page or changed selected transaction SHALL NOT authorize a clear or a new request
- **AND** the matching saved exchange SHALL allow one explicit Submit on its original connection

#### Scenario: Submit while a reused page is saving

- **WHEN** the local Reader releases the final key of a new handwritten exchange on an existing conversation page with the shortcut enabled
- **THEN** Buddy SHALL offer the same early listener with the new exchange directly below the input line and the complete earlier transcript below it
- **AND** Buddy SHALL leave the draft untouched until the verified save matches that page and transcript, even when the editor saves the draft with the answer
- **AND** an edit to the earlier transcript SHALL prevent the waiting submission from being dispatched

#### Scenario: Submit immediately after a typed reply

- **WHEN** the shortcut is enabled and Buddy finishes typing a reply to a typed question in a local or shared conversation
- **THEN** Buddy SHALL listen for the next Submit as soon as the final key is released, including while the reply is saving
- **AND** a waiting Submit SHALL be consumed only after the saved page and conversation confirm the same input boundary, with any new draft excluded from the reply
- **AND** a failed confirmation SHALL leave the input untouched and SHALL NOT start another request

#### Scenario: A draft saves before the first progress update

- **WHEN** a local typed question is already confirmed and a new draft saves before the first model progress update
- **THEN** the same page and unchanged transcript SHALL remain eligible for an explicit Submit
- **AND** a draft save alone SHALL NOT dispatch a request or authorize writing over the draft

#### Scenario: A draft prevents the previous answer from being written

- **WHEN** the user starts the next draft on a verified Local or Shared question while Reader is answering a typed or handwritten question, and the edit prevents delivery before the write starts
- **THEN** Buddy SHALL preserve the draft, keep the generated answer as unconfirmed context and accept a fresh explicit Submit from that question
- **AND** when the handwritten question and the new draft are saved together, only the input line may differ from the expected page and the follow-up SHALL retain the original source
- **AND** the draft SHALL NOT itself submit, trigger another model call or authorize changing the previous exchange
- **AND** a different page, changed transcript, superseded conversation or uncertain write SHALL NOT qualify as this input boundary

#### Scenario: The user explicitly corrects an earlier answer

- **WHEN** a user explicitly corrects the prior answer in the follow-up or there is a verified correction in its bound history
- **THEN** the Reader prompt gives the correction priority without rewriting or duplicating the earlier reply.

### Requirement: A saved draft survives a fresh visit to its bound conversation

After restart, Buddy SHALL recognize the current unsent top edit on a locally bound page when the verified conversation and its earlier contents still match. Reading the draft SHALL leave the page and ledger unchanged. Only an explicit Submit for the current edit may commit that text.

#### Scenario: The tablet saves an answer and the next draft together

- **WHEN** the user reopens the conversation after Buddy restarts and continues typing above the saved answer
- **THEN** Buddy recognizes the whole draft, excluding the answer and prior exchanges, and waits for Submit.

#### Scenario: Return to a note requested by hand

- **WHEN** the local resident editor saves a Writer draft and an unsent revision request together, then the user returns to that conversation
- **THEN** Buddy SHALL recover the revision request separately from the displayed note only if the saved text, binding and Writer result revision still match
- **AND** returning SHALL leave the original draft unchanged and make no new submission or export

#### Scenario: Show the complete note requested from a handwritten page

- **WHEN** a Local or Shared Writer request has a generated note and the matching RM2 editor has the saved conversation heading with an empty input
- **THEN** Buddy SHALL insert the request and complete projected note together above any earlier history when the full exchange fits 16,384 UTF-8 bytes and the transcript fits 60,000 bytes, even if the keyboard cannot type the text.
- **AND** Buddy SHALL preserve the original Markdown, About line and any export result. It SHALL verify the exact saved exchange before using it as evidence for a separate reviewed Save.
- **AND** other editors and oversized drafts retain their existing output behavior. A refused or uncertain insertion SHALL NOT cause a second write, generation or export.

#### Scenario: Review and refine a Local or Shared Writer note after Return

- **WHEN** a typed request creates or revises a Local or Shared note in the matching RM2 editor and the projected note with its question fits the 16,384-byte exchange and 60,000-byte transcript limits
- **THEN** Buddy SHALL insert the complete formatted draft in one edit below the saved question and above unchanged history, even when the keyboard cannot type it. The original page, visit, saved question and exact Writer result SHALL match at dispatch.
- **AND** a Local refinement SHALL use the retained Markdown draft. A successful display SHALL NOT turn it into a Reader answer or trigger export.
- **AND** Buddy SHALL independently verify the saved text and the unchanged visit before offering a follow-up with that draft revision. A separate reviewed Save still requires the full draft.
- **AND** other editors and larger spans retain the existing keyboard or notice path chosen before input. Neither a notice nor an uncertain edit SHALL authorize a reviewed Save or automatic retry.

#### Scenario: Return to a shared Writer draft

- **WHEN** the same tablet reopens a shared conversation after saving a full Writer draft with unsent typing above it
- **THEN** Buddy SHALL restore the input separately from the note only while the displayed draft revision, conversation, page binding and note text still match
- **AND** reopening SHALL NOT submit, refine or export anything
- **AND** a shortened receipt without the full draft SHALL NOT authorize a reviewed Save

#### Scenario: Submit a new action on a full Shared note after an editor restart

- **WHEN** the same tablet verifies the locally saved full note, page placement, profile, draft revision and conversation in the current editor
- **THEN** Buddy SHALL preserve unsent text and accept a new explicit revision or Save for that note, including after confirmed Save feedback
- **AND** a Save SHALL require the cleared page to match the submitting session and visit before export. It SHALL use the original Markdown and correlation.
- **AND** an earlier command, a Reader answer, a changed note or a shortened receipt SHALL NOT authorize export.

#### Scenario: The editor did not confirm clearing

- **WHEN** Buddy restarts after committing a submitted question and the same text remains visible
- **THEN** the prior draft boundary cannot authorize a second submission, clear or model request.

#### Scenario: Continue a locally verified Shared Reader page after the tablet editor restarts

- **WHEN** the current editor shows the same locally bound Blank Start heading, completed Reader transcript or Reader error message, the device's saved boundary matches the selected conversation and placement, and the user submits a new question
- **THEN** Buddy SHALL accept it once and verify the new question and answer against the current editor session without changing which page owns the conversation
- **AND** a missing or mismatched boundary, imported history alone or a previous editor's Submit SHALL NOT grant a write or start a model request.

#### Scenario: A new question follows an interrupted clear

- **WHEN** Buddy verifies the same bound transcript in a fresh editor session after restart and the user explicitly submits different text there
- **THEN** Buddy SHALL accept the new question once and retain the earlier question in history without clearing or sending it again.
- **AND** only the outstanding clear for that exact retained question may be superseded. A page visit, file save or new draft ID alone SHALL NOT release an editor operation.

#### Scenario: The editor confirms preservation on the same visit

- **WHEN** the local Reader has retained a question, the editor confirms it left the draft in place and the original page and transcript still match
- **THEN** Buddy SHALL listen for a different explicit Submit without requiring a page turn or restart
- **AND** submitting unchanged text SHALL leave the listener available without clearing the text or sending another request
- **AND** an unknown removal outcome SHALL NOT authorize this recovery

#### Scenario: Typing begins before the first save

- **WHEN** the editor saves a completed blank conversation title, Writer result or terminal notice together with the user's first top edit
- **THEN** Buddy SHALL recognize only the user's edit as the unsent draft while preserving the verified display, earlier history and original page identity.
- **AND** readback SHALL NOT issue more keys, confirm a Reader answer, replace a newer conversation revision or submit the draft.

#### Scenario: Submit again above a verified failure reply

- **WHEN** the service remains healthy and a typed request fails after Buddy verifies the saved notice on the original conversation and exchange
- **THEN** the enabled editor SHALL accept a fresh explicit Submit on that visit without requiring navigation or automatically resending the failed question
- **AND** the failure SHALL remain recorded as such. An unverified notice SHALL NOT supply a draft boundary.

#### Scenario: Reopen a verified shared Reader error

- **WHEN** a typed Reader request in a shared notebook fails at the provider and the user returns to the saved error in the same tablet editor
- **THEN** the enabled input line SHALL accept a new explicit Submit and preserve an unsent draft without replaying the failed request
- **AND** the failed exchange SHALL stay out of the new question's model history. A changed notice, page binding or intervening turn SHALL invalidate that input boundary.

#### Scenario: Recognition fails on a reused shared page

- **WHEN** a new handwritten request reaches recognition on a shared conversation owned by this tablet, and the provider fails or reports no selection
- **THEN** Buddy SHALL place one brief notice above the earlier exchanges on that page without calling the answer model or inserting another page
- **AND** Buddy SHALL require the same saved conversation, empty input and current destination as for a recognized question, and preserve unsent text

#### Scenario: Continue after a shared handwritten request fails

- **WHEN** the editor confirms the saved error for a handwritten request that failed during recognition or answer generation
- **THEN** Buddy SHALL accept a new explicit question on that conversation, including after reopening it on the same tablet
- **AND** a typed question can use the original page image without treating the failed exchange as model history
- **AND** a new hold uses fresh handwriting, preserves earlier exchanges and never resends the failed request
- **AND** a changed notice, different binding or unconfirmed save SHALL NOT authorize input

### Requirement: Submit the first typed question on a new local Reader conversation

On the ordinary local installed Reader route, Buddy SHALL prepare an empty bound conversation after the released three-contact Blank Start without committing a turn or starting a model request. After verifying its saved title and empty conversation revision, Buddy SHALL use the existing opt-in editor subscription for the first typed question.

#### Scenario: Submit on a verified title-only page

- **WHEN** the user explicitly submits the current top edit on the new bound conversation through the opt-in editor
- **THEN** Buddy commits the exact text as the first user turn and handles clearing and answering through the existing bound Submit flow.

#### Scenario: Preserve the unsent first edit across a save or restart

- **WHEN** the title is saved together with a top edit, or Buddy restarts and reopens the same empty conversation with that edit
- **THEN** Buddy recovers only the exact unsent top edit when the saved title, page binding and conversation revision still match, and leaves the text on the page until explicit Submit.
- **AND** a save or reopen commits no turn and starts no model request.

### Requirement: A later Reader Submit supersedes an unfinished generation in the same conversation

When the installed input owner accepts a new user submission for the same bound conversation during generation, Reader SHALL preserve both exact user turns in their original order and prevent the earlier request from publishing a superseded answer. Reader SHALL use the provider's verified in-flight interruption when supported. Otherwise Reader SHALL cancel and join the owned request before starting one replacement model request with both user messages. The replacement SHALL answer the newly submitted turn. Raw input, unrelated navigation and duplicate submissions SHALL create no turn. An unfinished question SHALL add no inferred assistant turn.

#### Scenario: The provider cannot accept a new message during its current request

- **WHEN** the same conversation accepts a second genuine Submit before the first request has produced an answer
- **THEN** the first worker is canceled and joined, its late result cannot be saved or displayed, and one replacement request receives both committed questions in order with no inferred prior answer.

#### Scenario: Submit a typed clarification while Reader answers a handwritten question

- **GIVEN** the local Reader has displayed a handwritten question, the answer is pending and the user has enabled the Submit shortcut
- **WHEN** the saved question matches the original conversation and the user submits a new message on that visit
- **THEN** Buddy SHALL retain both questions, stop the earlier generation and pass the accepted draft to the typed receiver once on the original editor connection
- **AND** Buddy SHALL NOT delay the first answer request for a save, publish a superseded answer or treat an unsent edit as Submit

#### Scenario: A typed clarification arrives on a shared handwritten question

- **GIVEN** the enabled editor is showing a saved handwritten question on a new or reused conversation page during generation
- **WHEN** the same live visit receives an explicit Reader Submit and the shared selection still belongs to the displayed question
- **THEN** Buddy SHALL commit the new message to that shared conversation, keep the original source and answer both messages once after the old worker exits and the accepted draft clears
- **AND** an idle visit, stale selection, unrelated page or Writer Save command SHALL NOT authorize a replacement or a draft clear

### Requirement: Identify an explicit correction of a handwritten question

Reader SHALL accept a correction through ordinary Submit as a new user turn, preserve the original exchange and give the correction precedence when answering. It SHALL NOT interpret an edit to displayed history as a submission. Handwriting learning SHALL require a confirmed correction associated with one exact original handwritten user turn and its retained capture.

#### Scenario: The user clarifies a misread word

- **WHEN** the user submits “Actually, I meant blue, not glue” in the conversation
- **THEN** Reader retains that exact message and presents the new exchange above the original question and answer without rewriting either

#### Scenario: Buddy reads the question but misses its subject in a shared notebook

- **WHEN** Buddy saves the handwritten question and a clarification on the new conversation page
- **THEN** the user can submit a new message there, including after reopening the unchanged conversation
- **AND** Reader uses the original image and handwritten question without treating the clarification as a model answer or enrolling a handwriting example
- **AND** a changed notice or stale conversation cannot authorize that submission

#### Scenario: A handwritten follow-up on a shared page needs clarification

- **GIVEN** the current device owns the bound conversation page and its saved history still matches
- **WHEN** Reader can read the new question on the source page but cannot identify its subject
- **THEN** Buddy inserts the question and a request to rephrase together above the earlier exchanges without calling the answer model
- **AND** Buddy preserves the page heading, input line and earlier exchanges
- **AND** with Submit enabled, the user can send a new message after the exact save without leaving the page

#### Scenario: A typed turn uses the same source image

- **WHEN** a typed follow-up inherits the image of an earlier handwritten question
- **THEN** only the interpreted user turn that owns the capture is eligible as the handwriting source

#### Scenario: The clarification cannot teach handwriting

- **WHEN** learning is disabled, the target is ambiguous or the original turn, page binding or capture no longer matches
- **THEN** the message remains a normal conversational follow-up and no handwriting example is saved

#### Scenario: Save a confirmed example in a shared notebook

- **WHEN** a correction message has been explicitly confirmed for the original handwriting in the current shared conversation
- **THEN** the running Reader SHALL save one example with the original image and corrected transcription without modifying conversation history
- **AND** replaying that confirmation SHALL return the original revision without another catalog request
- **AND** after registration the example SHALL be eligible for different handwriting images and excluded for its own source image

#### Scenario: Correct a handwritten instruction when refining a note

- **WHEN** a user types a correction to a handwritten Writer request or asks Writer to use a conversation containing a handwritten question
- **THEN** the follow-up history SHALL identify the original interpreted turns as transcriptions when their retained captures establish ownership
- **AND** a typed revision, an assistant reply or a turn that merely reuses an image SHALL remain unmarked
- **AND** the correction SHALL take precedence without changing earlier turns or authorizing learning

#### Scenario: Ask for a note after correcting a transcription

- **WHEN** a handwritten request asks Writer for a note and its Local or Shared history contains an earlier transcription and a later user correction
- **THEN** Writer SHALL identify the original handwritten input and give the correction priority, including in the history supplied for whole-notebook drafts
- **AND** the model history SHALL preserve eligible messages in chronological order without preparation records, failed or canceled turns, page-save receipts or a second copy of the current request
- **AND** these labels SHALL NOT expand the note's source, change stored messages or authorize learning

#### Scenario: Return to the handwritten source after a clarification

- **WHEN** the user asks another handwritten question and the bounded history includes an earlier transcription linked to its original capture and a later explicit correction
- **THEN** Reader SHALL identify the earlier transcription in the answer context and give the correction priority over that reading and earlier replies, regardless of their delivery state
- **AND** the original question, the correction and the current request SHALL remain distinct, with no new image read, model call or handwriting enrollment for this purpose
