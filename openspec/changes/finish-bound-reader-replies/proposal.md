## Why

A Reader question belongs to the notebook where it was asked. Today, leaving the conversation while an answer is pending can cancel a valid model request or replace its answer with a cancellation message.

## What Changes

- Show the retained Local or Shared answer when a touch interrupts delivery but leaves the saved handwritten question unchanged. Keep Return available for an unsent follow-up.

- Keep Return available in a Shared conversation when the saved page still contains a different version of the draft. Only a fresh submission can send the correction.

- Let a Local handwritten question finish saving after the answer arrives while the user is away. Deliver the retained answer on return to the unchanged conversation.

- Keep a canceled turn in Shared history when the Reader session ends during handwriting recognition or a handwritten or typed answer. Leave the notebook as it was when the session ended.
- Let the user send a new message after reopening a Local or Shared page that still shows the canceled typed question.

- Keep long handwritten questions and their About lines on Local pages when they fit the tablet editor. Preserve the question with its error message if the heading saves late.

- Insert the first handwritten question below the saved Shared heading with the RM2 editor. Keep math symbols intact and show a complete exchange if recognition finishes before the heading saves.

- Keep the input usable if the reader starts a new draft while Buddy is answering a typed or handwritten question. Preserve the draft and the generated answer separately.
- Keep Return usable when the previous typed request fails while the user is composing the next message. Restore the input on reopening a Shared clarification, including a request to choose a draft.

- Let enabled memory use the entire typed question or note instruction, up to the same byte limit as the reply field.

- Restore the input above a full Shared Writer draft after an editor restart. Require a new request to revise the note or an explicit Save to export it.

- Let a user continue a verified Shared Reader conversation or submit the first question on a saved Blank Start page after the tablet editor restarts.

- Recognize the installed editor and reuse an unchanged, empty conversation page when a first attempt fails before writing.
- Show temporary progress while Buddy reads another handwritten question on a local page or a shared page with an existing conversation owned by this device.
- Show a complete Reader answer with its citations when the native editor can insert the exchange, even beyond the simulated keyboard limit.
- Let people submit typed math, punctuation and longer questions that the installed RM2 editor can display exactly, including on a reused conversation page.
- Show the full note after a typed Local or Shared Writer request or revision when it fits the RM2 editor. Keep the saved note available for the next explicit instruction.
- Show the full request and note together when Writer starts from a handwritten page. Preserve existing conversation history and any separate export result.
- Have Buddy format the question and answer. Keep handwriting data separate from ordinary conversational replies.
- Accept a Reader transcription on an installed notebook even when the model leaves off the outer Reader label. If the marked question is legible but its selection is unclear, keep it for clarification. Keep Writer actions explicit.
- Explain when a Local or Shared typed Reader question cannot use the full conversation history, and suggest starting a new conversation.
- Show a shared typed question before loading the original image or connecting to the model. If preparation fails, keep the question visible, explain the failure and let the user submit again.
- Accept plain text for typed Reader answers in local and shared conversations, including when Writer is available.

- Bind the captured question and its reply to the original notebook, conversation page and exchange.
- Show a saved failure below the original handwritten or typed question when the user returns to that unchanged local page during the same Buddy session.
- Restore an unsent revision above a shared Writer draft on return to the same conversation.
- Show a new handwritten question and its answer or request for clarification above the earlier exchanges on a shared conversation page.
- On return to a shared page, show the saved provider error under its handwritten or typed question if this tablet still owns the same conversation.
- Show recognition errors above prior exchanges on a shared page, then let the user ask again after a failed handwriting or answer request.
- Let ordinary navigation proceed independently of a bound model request. Preserve the actual reply for its destination without writing into the newly viewed notebook.
- Exercise switching notebooks while a reply is in flight and verify the destination on return.
- Finish an accepted shared typed Reader reply once on return to its unchanged conversation during the same installed service run.
- When a new handwritten conversation has saved only its heading, show the original question and reply together on return.
- Continue a bound conversation from a generated answer while the tablet save remains unconfirmed. Preserve the exact reply, its separate delivery state, and the priority of an explicit user correction.
- Listen for a typed follow-up as soon as Reader finishes writing a handwritten exchange on an existing conversation page, just as on a new page.
- Accept an immediate follow-up on a new shared conversation even if the editor saves its first answer and the next draft together.
- Keep Submit available as each typed reply finishes on a local or shared page, including when the next draft saves before the first model progress update.
- Recognize an unsent follow-up when the user reopens the same conversation after a restart, even if the tablet saved it alongside the previous answer.
- Keep the local composer available for a different submission when focus changes before the editor can clear a retained draft.
- Let users start typing as soon as Buddy finishes a new conversation title, Writer draft or notice, even when the editor saves both changes together.
- Keep the next explicit Submit available after a verified failure reply, including a return to a shared notebook after a typed Reader request fails.
- Let the first typed question start an ordinary local Reader conversation opened with Blank Start. Reuse the opt-in Submit path after the title is confirmed on disk.
- Keep an installed RM2 draft editable if Buddy cannot display the submitted question exactly. Let the user edit it and submit again.
- On a new Submit during generation, preserve both requests in order and discard any superseded response. The installed input owner must supply a genuine submission before this path can run. Include a typed follow-up to a handwritten question while Reader is still answering, on both local and shared notebooks.
- Accept a correction as a new message, including after Buddy reads the question but cannot identify the selection. Preserve the original exchange and identify the handwritten turn from its retained capture.
- Keep that distinction when a conversation moves between Reader and Writer, including when the user revises a note by typing.
- Save an explicitly confirmed example in the open shared notebook store. A retry of the same confirmation must return the original revision.
- Retain the same distinction when a new handwritten question continues the conversation after a correction.
- Carry corrections into later Writer requests from the source page. Keep canceled attempts and internal page-save evidence out of the note prompt.
- Let a shared notebook user open an empty conversation in the installed editor and explicitly submit its first typed question.

- Keep an eligible queued Shared typed Submit when its handwritten answer is stored but page output has not begun.
- Show the first Local handwritten question in one native edit when its heading has already saved on the matching RM2 preview.
- Insert the Local handwritten question in one native edit above existing history on a matching reused RM2 Qt preview page, with room for the bounded reply.
- Show a submitted Local or Shared question in one editor operation above older messages on the matching RM2, before routing the reply.
- Publish a Local typed Reader answer after its saved question with one verified native edit on the matching RM2 Qt preview.
- Publish a Local Reader answer after its saved handwritten question with one verified native edit on the matching RM2 Qt preview.
- Show exact Shared Reader answers under saved handwritten and typed questions on that editor, including math symbols the keyboard cannot enter.
- Let a new explicit typed Local Reader follow-up use the exact saved handwritten answer as context after a definitive keyboard refusal.
- If the installed Shared Reader has saved an answer it cannot display in full, show the existing saved-answer notice on the verified conversation page. After a notice for a typed question is verified, allow another explicit typed submission on that page.

- Confirm an already-submitted reply or failure notice on return even when the editor replaces its saved scene in two steps.

- Keep an accepted typed Submit through a split scene replacement during draft clearing or question display.

## Capabilities

### Modified Capabilities

- `reader-cancellation-integration`: distinguish leaving a page from canceling a bound Reader request.
- `reader-progress`: show recognition progress on a reused conversation and make the optional Return shortcut visible while waiting for a question.

## Impact

Buddy’s installed Reader and its conversation history. The SDK still needs a compatible way to open the original conversation page and direct updates to it on the physical tablet.
