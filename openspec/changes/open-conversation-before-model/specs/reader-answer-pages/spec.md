## ADDED Requirements

### Requirement: A source submission opens its conversation independently of the model

The ordinary lower-right hold on a supported open source page SHALL capture the submitted source and promptly open its conversation. Buddy SHALL start placement as soon as it has the source identity and required source pixels. It SHALL confirm that the intended conversation page is selected before sending the first provider request, including one for routing or handwriting recognition. If the source already has an associated adjacent Buddy page, Buddy SHALL open it. Otherwise it SHALL insert one adjacent conversation page while preserving the source and any ordinary neighbor. The captured source and the selected conversation SHALL remain associated with the same pending request.

For the supported stock notebook path on RM2 3.29, the user's ordinary lower-right hold indicates that they have finished writing. Buddy SHALL use the saved selected source and its available handwriting for that request. It SHALL open the existing bound conversation immediately to the right, or create and select one adjacent conversation when safe placement allows it. Before the first provider request, Buddy SHALL confirm that the selected page is the intended conversation page and differs from the source. A same, incorrect, or unconfirmed page SHALL end the request without a provider call or a retry of an uncertain effect. This path requires neither proof of editor versus Page overview nor measurement of final-stroke save freshness. The existing live identity and capture contracts still govern the legacy native paths.

Answer size is checked when publishing the reply. A pending indicator is optional and SHALL NOT delay opening the page.

On the ordinary installed Local and Shared handwritten paths, Buddy SHALL submit the permanent `ReMarkableBuddies` heading once immediately after opening a newly created or previously bound conversation page whose blank first write is verified and available. Buddy SHALL check the live page and binding before writing. The heading SHALL precede recognition payload preparation and dispatch. Model dispatch SHALL NOT wait for the heading to be saved. Existing progress feedback and Blank Start SHALL keep their own behavior. Before appending a question, answer or failure reply, Buddy SHALL verify any heading it submitted for the request against the current conversation and preserve user edits. If a safe append cannot be established, the result SHALL remain associated with the original conversation. Buddy SHALL NOT repeat a heading or replace existing conversation text on reopening. Source pages SHALL retain their original contents.

The separately packaged RM2 3.29 `--stock-notebook-reader` path SHALL attempt the permanent heading once immediately after verifying a fresh blank insertion and its binding, or after reopening a previously bound blank page. For a previously bound page, Buddy SHALL verify the original binding and blank scene revision, confirm the request runs on the original owning tablet, and establish that the conversation has no prior history. Normal live page, write permission and Shared ownership checks SHALL still apply. This SHALL precede source image preparation, context capture and all model submissions, including combined Reader/Writer routing. Dispatch SHALL NOT wait for the heading save. Existing live page, binding, cancellation and selected-effect pin checks SHALL remain in force. A later failure, including source-rendering failure, SHALL reuse the submitted heading for a verified append or leave uncertain input alone. Unverified pages, pages with existing history, and Blank Start SHALL keep their existing behavior.

#### Scenario: A handwritten opening enters the permanent heading

- **WHEN** the installed Local or Shared service opens a verified blank conversation for its first handwritten request
- **THEN** it verifies the selected page and enters the body shortcut and fixed heading in one operation without a page read between them
- **AND** in Shared mode it keeps the selection pinned and confirms the target after claiming the write and before pressing the shortcut
- **AND** it releases the shortcut keys and checks for interruption before entering the title
- **AND** it stops on interrupted input without replaying the heading or continuing onto another page

#### Scenario: First handwritten request in a one-page notebook

- **WHEN** a user submits from a one-page notebook
- **THEN** the adjacent Buddy conversation becomes visible with the source page intact before the service sends its first provider request
- **AND** a later Reader or Writer reply appears in that conversation using the original source capture.

#### Scenario: A question is handwritten on registered notebook paper

- **WHEN** the installed native editor captures a handwritten submission on supported registered portrait paper
- **THEN** Buddy SHALL use the original editor capture including the paper and open the conversation before inference
- **AND** a newly inserted page with matching inherited paper SHALL be eligible for its first reply only after confirming its identity, position and empty scene
- **AND** an unknown template, a mismatched patterned target or existing writing on the new page SHALL NOT authorize a first write.

#### Scenario: An ordinary lined page follows the source

- **WHEN** the installed editor supports native insertion and the saved order and scene identify an unbound ordinary notebook page immediately to the right
- **THEN** Buddy SHALL insert the conversation before that page without first displaying it. The preserved page may use a different paper template and contain typed text or ink.
- **AND** its paper SHALL confer no permission to use it as a source or write a reply there. Keep the normal checks on the submitted page and the new destination.

#### Scenario: A saved notebook source opens an adjacent conversation on RM2 3.29

- **WHEN** the user finishes writing and submits an ordinary lower-right hold on a supported notebook
- **THEN** Buddy reads the available handwriting from the saved selected source and retains that source for the request
- **AND** Buddy reuses the bound adjacent page or creates and selects one adjacent conversation before the first provider request, and stops cleanly if the selected page is the source, the wrong page, or unconfirmed

#### Scenario: A new heading is submitted before recognition preparation

- **WHEN** the supported installed Local or Shared handwritten path opens a verified writable blank conversation
- **THEN** Buddy submits the heading once before preparing or dispatching recognition, even if recognition preparation or dispatch later fails
- **AND** model dispatch proceeds without waiting for the heading to save
- **AND** Buddy verifies the submitted heading against the current conversation before appending the reply.

#### Scenario: The separate RM2 stock notebook package opens an eligible blank page

- **WHEN** a Local or Shared request in that package opens a fresh verified writable blank page or reopens a previously bound page that meets the blank-scene, ownership and history checks, including before routing in combined mode
- **THEN** Buddy attempts the heading once before preparing source images, capturing context or sending a model request
- **AND** model dispatch does not wait for heading save
- **AND** if rendering the source or a later step fails, any failure reply reuses the submitted heading only with verified append authority. Uncertain input is left alone.

#### Scenario: The user returns to a conversation that opened without its first text

- **WHEN** a new source gesture on the ordinary installed path selects the same bound adjacent page, the saved page still matches the unused blank baseline and the first write remains available
- **THEN** Buddy submits the heading once on that verified page before preparing or dispatching recognition
- **AND** the question and answer follow on that page without a second insertion or a second heading
- **AND** if the editor moves the old page file aside while saving, only a completed replacement of that same page with the expected text can confirm the save.

#### Scenario: A Shared handwritten hold resumes an interrupted first opening

- **WHEN** ordinary installed native Shared Reader has created and bound an adjacent page but stopped before any output or turn, and the user submits another ordinary handwritten hold on the same source
- **THEN** Buddy SHALL authorize the first write on that original page only after verifying its original binding, current ownership, selected page and session, and blank scene, with no prior turn, claim or uncertain write
- **AND** Buddy SHALL submit one permanent heading before recognition and use the same page for the question and answer under the existing publication checks. It SHALL NOT insert another page or wait for heading save before dispatch.
- **AND** recovery SHALL require the most recent unstarted opening for that owner in the same running service, at the exact binding revision remembered during publication. Buddy SHALL discard that permission before its first keyboard input, even if the input fails. Empty files or a service restart SHALL NOT establish permission. Explicit Blank Start and nonempty conversation reuse retain their existing behavior.

#### Scenario: The conversation changes before publication

- **WHEN** the user edits the heading or the conversation contents while the request is pending
- **THEN** Buddy preserves those edits and appends only if it can verify a safe write against the current conversation
- **AND** if it cannot, the result stays with the original conversation without resubmitting the heading.

#### Scenario: A conversation already exists beside the source

- **WHEN** the user submits again from the associated source
- **THEN** the existing conversation opens before the first provider request, preserves its previous turns, and the notebook page count stays the same.
- **AND** Buddy preserves its existing heading or user edits without inserting a duplicate heading.

#### Scenario: A handwritten question goes above earlier Local exchanges

- **WHEN** Buddy prepares a recognized question on an existing Local conversation page
- **THEN** it checks selection before starting a new save watch or reuses the watch established when reopening the page after an editor upgrade
- **AND** it checks the live document, page and order immediately before input without an extra selection read during renderer setup
- **AND** a different selection or changed transcript prevents the write without losing earlier exchanges

#### Scenario: An exact confirmed insertion already explains the Local adjacent binding

- **WHEN** an immediate Local handwritten reopen already has an inspected insertion binding for the captured source and the confirmed journal entry matches the conversation, document, source, target and original before and after order
- **THEN** Buddy MAY use that binding for the historical match without repeating full history inspection. Validate and retain each operation independently.
- **AND** at the existing pre-swipe binding check, Buddy MAY reuse the fully inspected association for that exact destination only if the entire in-process Store index stayed unchanged since before inspection. Any commit, import, availability loss, index reload or different destination SHALL require the prior full pre-swipe lookup.
- **AND** Buddy SHALL perform the full selection and binding revision check after the swipe, and retain all operation, live source, order, target and binding checks at their existing effect boundaries. Foreign, non-inserted, missing, deleted, conflicted, unconfirmed or recovery cases gain no shortcut, and other or unresolved journal attempts keep their existing checks.

#### Scenario: Preparing a Local heading, handwritten question or reply beneath it

- **WHEN** Buddy prepares the first heading or a handwritten question on an already opened Local page, or appends below the heading or question
- **THEN** setup SHALL check the current page binding and conversation root together, including the original receipt, binding revision and any required result revision, without reading the entire history
- **AND** before input Buddy SHALL verify the current full association and its stored evidence after setup and any prefix readback. A changed binding, stale result, mismatched prefix or invalid evidence prevents input.
- **AND** these records alone SHALL NOT authorize input or replace the live page and order checks

#### Scenario: First heading immediately after creating a Local page
- **WHEN** Buddy has fully inspected a newly bound page with no turns and only the root, binding and receipts without marked questions or admitted requests
- **THEN** Buddy MAY reuse that inspection for the heading only if the store index is unchanged from before inspection through renderer setup
- **AND** any intervening publication SHALL require another full inspection before input
- **AND** the live destination, order and first-write checks SHALL still apply

#### Scenario: A Local conversation shares storage with unrelated notebooks

- **WHEN** Buddy checks original transaction evidence before reusing a conversation
- **THEN** it SHALL resolve each member directly from the committed object index in manifest order without scanning unrelated revisions for each member
- **AND** reopening the store SHALL preserve exact evidence validation, including refusal of missing or changed members and ambiguous original transactions

#### Scenario: A reopened conversation has several saved requests

- **WHEN** Buddy verifies a Local page association or prepares a follow-up from a captured conversation
- **THEN** it SHALL look up the saved requests and receipts in the same snapshot index used to check that conversation, without rescanning all records for each lookup
- **AND** a missing, conflicting or replaced receipt SHALL still prevent reuse of that history
- **AND** a later page check SHALL use a fresh snapshot

#### Scenario: Saved history contains an older exchange

- **WHEN** Buddy reads back the installed Reader page after a distinct new exchange
- **THEN** it SHALL only confirm the new exchange when it is saved above earlier exchanges, with prior content, formatting and scene records preserved
- **AND** an incomplete save stays pending and an out-of-order save leaves the reply in Buddy history without a verified page publication.

#### Scenario: Opening fails

- **WHEN** Buddy cannot create or select the intended conversation page and confirm its identity
- **THEN** it sends no provider request for that gesture and preserves the source and unrelated pages.

#### Scenario: The user switches pages during the request

- **WHEN** the conversation opened and the user moves to a different page before publication
- **THEN** the newly selected page and its contents are preserved
- **AND** the outcome stays associated with the original conversation.
