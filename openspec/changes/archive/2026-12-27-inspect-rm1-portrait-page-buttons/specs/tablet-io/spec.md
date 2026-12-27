## ADDED Requirements

### Requirement: Read-only first-generation page button inspection
The Linux RM1 observation build SHALL provide an exclusive `--rm1-inspect-buttons` command to check the retained input device and both explicit SDK portrait plans without opening a writer, emitting input, reading a document or starting services.

#### Scenario: Confirm both plans against the idle controller
- **WHEN** the verified RM1 observer retains the unique read-only event1 GPIO descriptor with the measured identity, complete key capabilities and idle state throughout the samples
- **THEN** the command SHALL succeed only if the portrait SDK plans select right key 106 for Next and left key 105 for Previous.
- **AND** the fixed report SHALL grant no permission to navigate and SHALL make no claim about the live view, orientation or completed page turns.

#### Scenario: Preserve a rapid press and release
- **WHEN** the kernel samples key state during observer initialization or either plan check
- **THEN** an independent read-only client for the same button device SHALL already be open for polling alone, retaining its queue until the final check.
- **AND** any activity reported by that client SHALL prevent success even if the sampled key state is idle.

#### Scenario: Refuse incomplete evidence
- **WHEN** a profile, descriptor, inventory, plan, complete key map, idle state or activity check is missing, changes or fails
- **THEN** the command SHALL refuse with a fixed error, without consuming queued input, selecting a swipe or falling back to another model.
