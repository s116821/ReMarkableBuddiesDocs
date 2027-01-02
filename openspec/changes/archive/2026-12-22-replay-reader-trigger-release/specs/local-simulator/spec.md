## ADDED Requirements

### Requirement: Reader trigger on release

A Reader scenario with `trigger_on_release` enabled SHALL use the installed Reader's single-contact gesture rules. The trace SHALL record the trigger at full release. Scenarios that omit the option SHALL retain the standalone hold timer.

See the [interrupted hold scenario](https://github.com/s116821/ReMarkableBuddies/blob/55faa2b4002c2fdedcda3b07ad7f3ee6815ec31c/docs/simulator/scenarios/interrupted-hold.json) and [CI assertions](https://github.com/s116821/ReMarkableBuddies/blob/55faa2b4002c2fdedcda3b07ad7f3ee6815ec31c/tests/simulator.rs#L496-L525).

#### Scenario: Leave the corner and return

- **WHEN** a finger leaves the configured corner, returns without lifting, stays two seconds and lifts
- **THEN** that contact causes no trigger, and a fresh uninterrupted corner hold of at least two seconds triggers once when released.

#### Scenario: Missing release

- **WHEN** the last frame still shows the finger in the corner after two seconds and no earlier contact qualified
- **THEN** the replay ends with the invalid hold error, both pages unchanged and no model request.

#### Scenario: Standalone stationary hold

- **WHEN** a scenario omits the option and ends with a stationary finger in the corner
- **THEN** the standalone timer can trigger at two seconds without a release frame.
