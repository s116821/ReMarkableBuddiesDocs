## Context

Buddy captures a marked source page and opens or reuses an adjacent conversation page before asking the model. Its foreground writer sends input to the page on screen, which can change while the model is answering.

## Decisions

Capture the source and destination identities once. Carry the same conversation and exchange through recognition, generation and placement. Normal navigation may revoke permission for foreground input. It cannot cancel already accepted model work. Keep explicit cancellation, service failure and source or destination conflicts distinct.

Use a page-addressed writer when the installed backend can update the original destination while another notebook is open. A foreground-only writer preserves the exact unanswered delivery against the original exchange. It must never navigate back, type into the new notebook, or announce delivery before it is confirmed. Keep any output with an uncertain prior effect separate from a write that has never been submitted.

Reader uses a complete generated answer in the next request on its bound conversation even if the last page write is pending or unconfirmed. Match the stored conversation, notebook and page when assembling bounded history. Include the exact answer once in chronological order and retain its separate delivery outcome. An explicit user correction takes precedence. An unconfirmed save supplies no evidence of a correction or of the current page contents. Reading context leaves delivery unchanged and grants no native permission. This is a narrow exception to the default draft exclusion described in [durable conversation context](../durable-conversation-context/design.md).

A later accepted Submit may arrive while the earlier question is still generating. If the earlier request has not produced an answer, retain its user message without an assistant turn. Preserve both committed user messages, revoke the old response's authority, and use a verified in-flight interruption if supported. Otherwise cancel and join the prior worker and send a fresh request containing both messages in order, with the newer one as the current turn. The installed input owner must deliver the new Submit and its exact committed text while the earlier request is active. Ordinary keys, page movement and unreadable editor state supply no new message.

### Delivery after the user returns

The installed service's existing file notification watcher follows a specific scene file to verify a write already submitted. An equivalent notification for stock selection changes could wake the idle service. A notification supplies no foreground identity or write authority. Before sending keyboard input, verify the active notebook, page, current visit and unchanged target through the live adapter.

The current foreground writer requires a live request lease, which the service releases when generation ends. Keyboard delivery on return needs fresh write admission for the verified visit. Claim the pending reply before the first effect. Duplicate notifications must not submit a second write. If a previous effect is uncertain, reconcile it before attempting delivery.

[Buddy #380](https://github.com/s116821/ReMarkableBuddies/pull/380) stores a verified digest of the question scene with the deferred reply and pins the original question and binding revisions. Use that digest to compare the persisted scene on return. The installed [page observation](https://github.com/s116821/ReMarkableOpenSDK/blob/v0.2.0/src/native_adapter.rs#L130-L147) supplies a page ID and order. The [current renderer](https://github.com/s116821/ReMarkableBuddies/blob/07e00394d1464d6d5705bf1eb31970d21568f810/src/workflow/resident_output/development.rs#L1350-L1398) selects body mode and types under the original request's guard. Before sending keyboard input on a fresh visit, verify the current editor contents, including any unsaved edits, and the insertion point after the saved question. A supported page-addressed append can deliver the exact reply once to the original exchange while another notebook is open if it preserves independent edits and confirms the result. Leave the reply pending when the writer cannot verify its preconditions.

### Recovering a draft after a restart

The installed Reader requires quiet input through the last answer key. After
release, its page observer checks the saved reply against the original editor
session, page and visit. Reader sends no more keys and needs no screenshot.
Like the stock Reader, it excludes only a possible edit below the heading
from the comparison and records the boundary after the answer commits.

One save can contain both the answer and the next draft. Keep the actual file digest as delivery evidence. For each verified local conversation page, cache only the character count and a fingerprint of the conversation without the draft. Include the store generation, owner, page binding and conversation revision in that fingerprint. Replace the entry on the next verified presentation. Keep it out of sync and backups.

On a fresh visit, the count locates a possible edit directly below the heading. Accept it only if removing that span in memory reproduces the fingerprint, including layout, formatting, earlier turns and ink. A missing or stale entry leaves the page alone. A successful Submit changes the conversation revision before clearing, so a lost acknowledgement cannot make the same draft eligible after restart. The native editor supplies a deliberate Submit and clears only the same revision and draft after the user turn is durable. The receiver checks that the original conversation, layout and ink remain intact before requesting an answer. A confirmed Reader reply supplies the next comparison point only when it matches the latest completed turn on that visit. Losing that comparison point never repeats delivery.

### Submitting a draft in the local preview

The ordinary local Reader preview requires the matching Qt editor plugin and an explicit keyboard trial. After verifying a new answer or follow-up on disk, Buddy keeps that transcript boundary in memory. While idle, Buddy subscribes through an authenticated connection to the focused editor on that page. Waiting for the user holds no write lease and has no typing deadline. A page save or a change of focus cannot submit a draft.

At startup and after a saved selection changes, the idle service can recover the boundary for the open conversation. It watches the settings and notebook directories for completed writes and replacements. These events only prompt a fresh check. Buddy reads the scene only for a locally bound conversation and checks the visit and cached fingerprint. It subscribes to the matching page through the live editor, which checks the selected document and page before accepting a draft. A page change can reach Buddy before the old listener closes. Keep that notification until the listener releases the connection. If the two saved records disagree or the active page does not match, the draft stays on the tablet. The next settings or notebook metadata save can prompt a fresh check. No polling timer, model call or write is needed to restore the listener.

For an opt-in keyboard trial, `REMARKABLE_BUDDIES_PREVIEW_SUBMIT=return` maps Return or an input method's newline at the end of the draft to Submit. Leaving it unset keeps the stock Return behavior. The permanent shortcut is undecided.

On Submit, Buddy checks the original visit under a fresh input guard and saves the exact text with its draft ID. Only then can the editor clear that same draft. If the clear is uncertain, preserve the saved turn and do not submit it again. Buddy reads the saved page and uses file notifications if the edit has yet to reach disk. It needs the unchanged transcript without the draft before it continues.

Once the editor confirms the clear and the saved page matches the original conversation on the same visit, Buddy attempts to type the new exchange immediately below the heading. Keep the input guard acquired on Submit through the last key. Check the editor process before each write and save the session and page identity with the readback. A page change, conflicting edit or failed save can leave a retained turn without confirmed delivery. This reply requires no insertion or navigation.

After the submitted question is confirmed on disk, arm the opt-in Qt editor subscription for that visit while the answer is generating. The editor event supplies the next explicit Submit without a polling timer. Apply the same visit and draft checks before committing the exact text, and clear only the accepted draft. A save alone leaves edits in place.

For the [same-conversation supersession requirement](specs/reader-cancellation-integration/spec.md#requirement-a-later-reader-submit-supersedes-an-unfinished-generation-in-the-same-conversation), committing the second question invalidates the earlier output. Cancel and join Buddy's earlier provider worker, then hand the committed second turn to the outer loop for one replacement request. The handoff reuses the existing turn and draft ID. Joining the local worker establishes local cancellation only. Provider-side cancellation remains unverified.

## Immediate typing after a presentation

Once Buddy releases the last key for a new title or Writer result, use the same read-only save watcher as a finished answer. Carry the exact conversation revision that created the title or authorized the Writer result. A later save may establish an editable starting point only while that revision and page binding still match. A title, draft or notice cannot settle a Reader answer.

For a terminal typed notice, compare the original target's saved content independently of keyboard activity. Keep foreground checks on the intermediate question because Buddy still has keys to send. In both paths, exclude only a separable top edit from the comparison and retain the real file digest.

## Verification

Start a question in A and open B while the model is working. Verify B stays visible and unchanged, then return to A and read the answer once in the original exchange. Check that reopening A used the saved reply. A writer that supports updates by page ID can also demonstrate delivery while B is still open.
