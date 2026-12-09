## MODIFIED Requirements

### Requirement: Successor navigation and identity heuristic

The automatic native acquisition path SHALL first resolve current Buddy-page reuse using the stored conversation binding and current page identity. A relevant current Buddy page SHALL be reused without a successor navigation attempt. Otherwise the path SHALL retain the ORIGINAL source identity/order, resolve its immediate successor, reuse a qualified relevant Buddy successor, or insert after that original source and before a positively identified non-Buddy successor after fresh placement revalidation. A verified end of document SHALL allow qualified creation after the original source once current-page reuse is ruled out. Unknown recognition/association SHALL not authorize creation. Verified RM2 navigation SHALL use ordered native identity and fresh settled pixels under the reader-responsiveness contract.

The explicitly authorized legacy/manual fallback SHALL retain its one-successor visual heuristic when the resident profile cannot be selected and the ordinary portrait route is admitted. Missing portrait admission or an unsupported ordinary layout SHALL refuse before a swipe. Masked screenshot similarity at least0.999 SHALL still identify unchanged pages. Neither failure nor refusal SHALL draw source feedback.

#### Scenario: Automatic end of document
- **WHEN** qualified current-page assessment rules out reuse and verified native order has no successor after the original source
- **THEN** the automatic path may create after that source under the native creation/identity/preservation gates; a callback alone does not establish a usable target

#### Scenario: Legacy fallback has no successor
- **WHEN** the selected legacy/manual fallback has no known successor or its next-page attempt leaves the screenshot sufficiently similar to the source
- **THEN** no answer is written and a non-ink NoSuccessor diagnostic is recorded without creating a page or swiping backward

#### Scenario: Physical gesture and completion
- **WHEN** navigation requires a swipe
- **THEN** ordinary product gesture timing remains15 steps at10ms after50ms initial contact; verified-layout completion uses correlated state, and unsupported ordinary layouts refuse before emission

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
On a verified blank standalone successor the system SHALL select body style, type the display heading and spacing, and render the answer without waiting for or recording a heading image. It SHALL enclose each new block in `<Start of Q-A block for Q @ (x, y)>` and `<End of Q-A block for Q @ (x, y)>`, using identical normalized selected-content coordinates formatted to at most two decimal places without redundant trailing zeroes. Between these delimiter lines the system SHALL type Q: question, two newlines and A: answer; a newline SHALL precede the closing delimiter and terminate it. The former --- footer SHALL NOT be emitted for new blocks. Source: REM-31; REM-11 comments55ffdaa9/fedb3b45/71501e9a; src/workflow/mod.rs compose_qa and orchestrator.rs render_answer.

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

### Requirement: Reusable page decisions and Q&A composition
The workflow SHALL expose reusable source-page verification and pure answer-page classification/Q&A composition helpers, preserving existing thresholds, masks, formatting and verified completion semantics. Recovery SHALL use the single-attempt policy in Invalid successor recovery. Source: src/workflow/mod.rs, src/workflow/navigation.rs and src/workflow/orchestrator.rs.

#### Scenario: Equivalent navigation comparison
- **WHEN** forward movement or return-to-source is verified
- **THEN** both use the same masked source-page identity helper at threshold 0.999.

#### Scenario: Regression coverage
- **WHEN** rendering and classification regression tests run without device access
- **THEN** they cover blank and occupied pages, including old or copied headings, UI-mask changes, different image sizes and exact Q&A separators/line breaks.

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

## REMOVED Requirements

### Requirement: Legacy classification is not positive non-Buddy or relevant ownership evidence
**Reason**: The image-classification bridge only modeled legacy ownership.
**Migration**: Use the existing binding lookup and fresh page identity to establish reuse.
