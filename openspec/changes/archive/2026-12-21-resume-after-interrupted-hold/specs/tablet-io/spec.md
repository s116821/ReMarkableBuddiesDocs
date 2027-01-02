## ADDED Requirements

### Requirement: An interrupted release leaves Buddy available

Before starting a resident Reader or Blank Start request, Buddy SHALL discard a release accompanied by unrelated input or an unfinished contact frame. If input observation remains healthy, Buddy SHALL listen for a fresh gesture without replaying the first release or restarting the service.

#### Scenario: Another action overlaps the release

- **WHEN** a keypress accompanies the release or either observer sees conflicting input during handoff
- **THEN** the interrupted gesture starts no conversation or provider call
- **AND** a later, independently completed gesture can start one request in the same service.

#### Scenario: A device stops reporting reliably

- **WHEN** an established observer reports lost input or a read fails
- **THEN** Buddy reports the failure instead of treating it as a routine interruption.
