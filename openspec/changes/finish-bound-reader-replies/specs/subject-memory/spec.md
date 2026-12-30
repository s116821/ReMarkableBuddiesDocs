## MODIFIED Requirements

### Requirement: Bounded separate ordinary memory snapshots
New ordinary receiving composition SHALL validate the configured profile,
original document/global scope, provenance, expiry, diagnostics and existing
query/context bounds before model dispatch. It SHALL preserve exact request,
history and source data and label usable memory once as author-asserted contextual
data. It SHALL NOT grant effects or claim atomic freshness across model I/O.
For a typed submission on a bound Local or Shared conversation page, Reader and Writer
SHALL query enabled memory with the exact submitted text up to 4,096 UTF-8 bytes.
Other queries, including standalone inspection, SHALL retain the 2,048-byte limit.
Requests exceeding their limit SHALL refuse without truncation. Match, context,
read and model limits and disabled receivers SHALL remain unchanged.
Source traceability: memory/receiving.rs, writer/subject_memory.rs and
conversation/receiving/memory.rs.

#### Scenario: Original source scope on refinement
- **WHEN** a Writer refines an existing draft while another page is viewed
- **THEN** its memory query SHALL use the original validated source document and exact new request, with current Writer root/draft/image ownership preserved.

#### Scenario: Context failure after Reader interpretation
- **WHEN** a typed Reader has persisted an interpreted request but enabled memory is unavailable, malformed, unusably Partial or over budget
- **THEN** no model answer SHALL be generated and only a truthful bounded Failed/Canceled terminal fact MAY be recorded under existing operation/root guards; the receiver SHALL NOT silently omit memory and continue.

#### Scenario: Source evidence outranks associative instructions
- **WHEN** usable memory contradicts current source facts or contains tool/export or transcript-rewrite instructions
- **THEN** it SHALL remain separately labeled contextual data without operation authority, while actual request/history/source parts remain unchanged for independent semantic assessment.

#### Scenario: Relevant term at the end of a long typed message
- **WHEN** a valid composer request of 4,096 UTF-8 bytes includes the matching term only in its second half
- **THEN** the memory query SHALL include that term and use the same source scope as for a short question, including global-only scope for a blank conversation.
- **AND** a separate inspection request containing that text SHALL still exceed its limit.
