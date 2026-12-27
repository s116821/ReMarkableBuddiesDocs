## ADDED Requirements

### Requirement: First-generation restart risk and recovery planning
The development inspection and cross-process verification SHALL distinguish the health of both original RM1 services from authority to restart them. Neither interface SHALL issue service jobs, follow a failure dependency, change recovery policy or authorize an experiment.

#### Scenario: A healthy editor has a vendor failure handler
- **WHEN** a fresh observation on the measured first-generation profile confirms both original services and the loaded editor failure dependency
- **THEN** the fixed result SHALL include an explicit restart block while preserving the original-pair identity result.
- **AND** an unknown, missing or inconsistent completion policy on either unit SHALL prevent a successful observation, even if direct failure actions appear inactive.

#### Scenario: Isolated recovery after controller loss
- **WHEN** the development fixture exercises an interrupted handoff
- **THEN** it SHALL reject unsafe or expired admission, keep independent recovery available after admission expires, and model at most one editor start after independent controller termination and complete original group drain.
- **AND** a prior or uncertain start SHALL never be retried, sync SHALL never be started separately, and an incomplete pair or missing broker SHALL not be reported as restored.
