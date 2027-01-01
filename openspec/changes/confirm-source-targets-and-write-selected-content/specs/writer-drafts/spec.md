## ADDED Requirements

### Requirement: One highlighted passage can identify a note source

For a handwritten note request in Local or Shared, Writer SHALL accept one
clearly indicated highlighted passage without requiring a surrounding circle.
Writer SHALL use the existing regional mask and show the selected subject in About.

#### Scenario: Draft from a highlight
- **WHEN** the user asks for a note on one clearly highlighted passage
- **THEN** Writer SHALL draft only from that passage, exclude the request ink and leave the draft in Buddy

#### Scenario: The named mark is absent or ambiguous
- **WHEN** only printed shading is visible, the named kind of mark is missing or the request does not identify one clear region
- **THEN** Buddy SHALL report the missing selection on an admitted conversation page without drafting from the page, reusing a prior mark or exporting

### Requirement: Circled-only retained-source generation
The existing stored-target Writer command SHALL resolve exact ready target/frame/media, derive the deterministic original-frame region mask, normalize it through the existing complete-image handwriting path with one frozen context, and retain RegionSource proof. Only regional source units SHALL constitute requested coverage. Refine SHALL retain the draft original target/version after later retarget.

#### Scenario: Missing or partial regional source
- **WHEN** promised original media is missing or region normalization is partial/unreadable/refused
- **THEN** no complete regional draft/model fallback is admitted.


### Requirement: Typed circled-target ingress preserves source custody
Circled Writer input SHALL use the existing typed Writer dispatch, shared target understanding and original operation lifetime. A selected regional adapter SHALL validate its exact target/source/geometry/media under the existing joined phase guards and retain RegionSource in the actual locked preparation/result path. A derived mask SHALL NOT impersonate a captured native page or widen current capture admission. Fresh and retained target routes SHALL remain full-feature acceptance work alongside scope selection and required effect routes.

#### Scenario: Selected regional mask uses its own proof
- **WHEN** a deliberate circled request names an exact ready family6 target and complete Included source media
- **THEN** only the validated original-frame mask is normalized through the shared two-stage runner with one frozen context and unchanged original allowance
- **AND** original capture/page validation remains intact; no fabricated ResidentCapture, ordinal or native page proof is accepted.

#### Scenario: Fresh target is ambiguous or becomes stale
- **WHEN** shared interpretation cannot establish a bounded target, or source/target/policy custody changes before submission or publication
- **THEN** uncertainty/refusal is explicit and no complete regional draft or fallback to an older/broader source is published
- **AND** restart or unknown acknowledgment never renews its operation lifetime or model permission.

#### Scenario: Fresh identification shares original regional preparation
- **WHEN** an explicit eligible installed regional intent consumes a genuine retained capture
- **THEN** the regional normalization-child original exists before identification and fences both historic input variants
- **AND** identification and normalization guard absent parent X at their actual submission; interpretation uses its own child receipt, while drafting retains its own accepted X preparation
- **AND** all three submissions preserve the original release, fixed cutoffs, selected context, memory correspondence and read partitions without re-admission or repeated inference after unknown acknowledgment.

#### Scenario: Fresh region remains one exchange after normalization
- **WHEN** identification and complete mask normalization succeed
- **THEN** the same Writer user retains exact original capture and RegionSource correspondence, with no duplicate user request or broader requested coverage
- **AND** final Generated publication binds its validated About body so reopened history and note show one confirmation, preserving existing Reader presentation and frozen-source refinement.

#### Scenario: Ordinary installed ingress observes a regional intent
- **WHEN** the ordinary installed receiver observes queued regional generation, including an expired intent or one naming another document/page
- **THEN** that attempt explicitly refuses before refinement's expiry/page filtering can return a Reader fallback
- **AND** unexpired queued bytes remain intact for the selected receiver; an expired owned slot may be retired under its existing lock without authorizing Reader for that attempt
- **AND** an absent slot and the existing matching/foreign/expired refinement behavior remain unchanged.

#### Scenario: The installed Shared gesture requests a circled draft

- **WHEN** ordinary native Shared handwriting in a target-enabled Store yields `writer-circled` with one clear target from the same interpretation of its retained source capture
- **THEN** Writer SHALL use only the masked target for normalization and drafting. It SHALL keep the result in the same bound new or reopened conversation and show About once without exporting.
- **AND** a missing or ambiguous target SHALL NOT authorize export or a fallback to a whole-page draft. The installed Writer queue and separate stock route remain independently admitted.

### Requirement: Selected stock current-page notes use the shared submission

On the supported RM2 stock notebook path, Buddy SHALL route an ordinary “make a note from this page” request from an explicitly selected shared document through the same source hold and request interpretation used for Reader. A fresh Writer draft SHALL retain the original saved page image and the exact admitted source page and its captured order in the bound conversation. Selecting a shared document and creating a draft SHALL grant no export authority.

#### Scenario: A shared stock notebook requests a draft

- **WHEN** one stock source hold opens the adjacent conversation and the recognized request is to make a current-page note
- **THEN** Writer uses the retained stock capture and its verified page number to generate one editable draft for that conversation
- **AND** Buddy displays the saved draft or a short notice on the still-current bound page, without sending the draft to a note destination

#### Scenario: A shared notebook grows or moves its intact pair

- **WHEN** unrelated pages are added or the adjacent source and conversation move together
- **THEN** Buddy uses the source position in the order verified with this capture and reuses the conversation identified by its stable page IDs
- **AND** Buddy refuses an unverified source position without substituting a different page.

#### Scenario: The user leaves or draft generation fails

- **WHEN** a verified stock capture and binding remain admitted after the foreground changes
- **THEN** Buddy can finish the model and Store work for the original conversation, with keyboard output allowed only on its verified visible destination
- **AND** after an accepted Writer request fails to normalize or generate, Buddy retains the request and shows a short failure reply only if that conversation is still the verified visible destination.
