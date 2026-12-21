## Context

The current service captures the source, routes the request, verifies the interpreted question and generates an answer before it decides where to put the answer. A successful insertion can therefore look like a missed gesture for much of the request. A write to a notebook requires the correct destination. Opening the conversation requires the source and its page association, both of which are available earlier.

## Decisions

On submission, retain the source page identity and the capture from which the request will be read. Start opening the conversation as soon as those are available. Reuse the normal placement logic for new and existing pages. Carry the selected destination forward with the same request. The source stays the input to the model after the screen changes, including when Reader and Writer share the gesture and routing requires a model call.

Opening the page is a separate user-visible effect from publishing an answer. Check response formatting, text fit, and output destination when publishing the reply. If the person has left the conversation, keep its outcome for that conversation. An unrelated page must keep its contents. When a reply cannot be completed or displayed in full, use the existing fixed user-facing failure categories. Group equivalent failures where they lead to the same next step for the user. Keep provider payloads, request identifiers and diagnostics in the service log.

For a newly created conversation, submit the existing permanent heading on the guarded destination as recognition starts. Recognition can start before the heading is saved. At publication, verify the heading submission against the current conversation before appending the question, answer or failure reply. If that check cannot establish a safe append, retain the result with the original conversation using the existing write safeguards. Reuse the page as it stands, including user edits, and never submit another heading when reopening it.

The earlier text-fit change made a fully formatted answer a prerequisite for page creation. For ordinary handwritten submissions, this proposal supersedes that ordering and preserves the text-fit check at the actual write. A response that cannot fit still belongs to the conversation the user has already opened. [Earlier text-fit change](https://github.com/s116821/ReMarkableBuddies/pull/187)

Use the page operation's completion and the current destination at the point of writing. Reuse observations that still establish the needed facts. An additional full-page capture or service query on the ordinary path needs an identifiable state change or new question to answer. This change introduces no workflow timer. Pending feedback, when supported, belongs on the Buddy page and may update when the request state changes.

For the installed Reader save witness, compare the saved exchange against the original scene for the request. The retained baseline can prove the order of distinct exchanges when the new exchange precedes prior history and the earlier paragraphs, formatting and scene records match. A first exchange on a title-only page and incremental saves for the same exchange use the same original baseline. This readback cannot position a caret, establish the live input boundary or qualify placement on its own. Keep the stored reply when the native save cannot be confirmed.

On the supported RM2 3.29 stock notebook path, the hold indicates the person has finished writing. Retain the saved selected source and use its available handwriting after opening the intended adjacent conversation. The post-opening check establishes the distinct destination and its association with the original source. This scope does not ask the service to classify the rest of the screen or time the pen save. Record the observed opening and reply directly. No screenshot artifact or new workflow timer is required.

### Page reads during opening

An ordinary page observation or source capture used to read system service state twice before querying the companion broker, twice immediately after the query and twice after the device replied. The broker lookup only reads ownership. Start it after checking the live process, input, lease and deadline. Keep the complete pair of service samples immediately before the SDK call and another pair before returning the result. The same group, policy, invocation and job comparisons apply to each pair. A failed check ends the request. No service state is cached between operations.

This applies to ordinary page reads wherever they occur, including selection checks and output readback. Reconnect, development capture with its own time budget, insertion, recovery and final provider delivery keep their separate checks. The SDK timing includes transport progress and ownership polling. It excludes the surrounding service checks and cannot establish when the e-ink display changed.

## Verification

Observe the ordinary service at the point where it sends the first provider request. The intended conversation page must already be current. Exercise both a one-page notebook and an existing adjacent conversation. Refuse one opening and check that the provider receives zero requests. For a successful opening, delay the provider response and then release a success or a failure. Check the outcome in that same conversation. On the installed tablet, record gesture release, visible page opening, first provider dispatch and visible reply separately. A page saved on disk alone cannot establish when it became visible.
