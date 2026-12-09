## MODIFIED Requirements

### Requirement: Page and fault model
The simulator SHALL retain ordered pages and page-local text/marks, model end boundaries, unbound occupied pages and requested delays, and inject capture, input, rendering, no-motion and stale-capture conditions at declared operation calls. Shared recovery SHALL never exceed one reverse swipe. Explicit owner-change and external-input faults SHALL invalidate the retained request independently of wrong-page pixels. Source: src/simulator/device.rs; src/workflow/navigation.rs.

#### Scenario: Existing answers
- **WHEN** a standalone iteration reaches an occupied unbound successor containing an earlier answer
- **THEN** it preserves the page and makes no provider request. The installed bound-page scenario exercises reuse of a known conversation.

#### Scenario: Failed return
- **WHEN** an occupied successor rejects output and its return swipe makes no movement
- **THEN** the Device diagnostic is recorded without feedback ink or an answer, and no second return occurs.

#### Scenario: End page
- **WHEN** no successor exists
- **THEN** the workflow stays on the source and records NoSuccessor without feedback ink, reverse navigation or insertion.

#### Scenario: Owner or external input changes at operation boundary
- **WHEN** capture, navigation or keyboard output observes changed ownership or external input
- **THEN** cancellation remains latched, later operations stop and a fresh capture cannot silently repin the request.
