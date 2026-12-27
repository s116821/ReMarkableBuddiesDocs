## ADDED Requirements

### Requirement: First-generation Reader service continuity
The development RM1 Reader observation, service inspection and original-pair verification SHALL reject inconsistent service history even at the first sample. These checks SHALL only observe the loaded services and SHALL confer no restart authority.

#### Scenario: A restarted editor and surviving sync both appear healthy
- **WHEN** either unit reports an automatic restart, a restart count is unavailable or invalid, the two invocations are indistinguishable, or the editor did not demonstrably start before sync
- **THEN** the development observation SHALL refuse the pair even if both units are running and sync still owns the broker name.

#### Scenario: Reader prepares local requests from saved ink
- **WHEN** the developer requests a snapshot or a bounded wait for a Reader release
- **THEN** Reader SHALL capture a qualifying pair before input and require the same loaded services, process groups, policy and sync broker owner across the saved-source and rendering checks.
- **AND** failed continuity, input activity during preparation or an expired wait SHALL prevent success without retry, snapshot fallback, service control or disclosure of source or process details.
