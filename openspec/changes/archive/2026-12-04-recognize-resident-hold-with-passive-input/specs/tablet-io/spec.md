## ADDED Requirements

### Requirement: Resident gesture input distinguishes device feedback from user input

Buddy SHALL disregard Linux LED updates, sound output, key-repeat settings and `MSC_TIMESTAMP` when recognizing a resident Reader hold and checking for interruption during the resulting request. The user SHALL still have to complete and release the configured hold. Genuine unrelated input SHALL cancel the gesture or interrupt the request, including when delivered alongside device feedback. A lost input frame SHALL prevent the affected request from proceeding.

#### Scenario: Device feedback accompanies a lower-right hold

- **WHEN** a single finger completes a configured lower-right hold and releases while a keyboard reports device feedback
- **THEN** Buddy accepts one release and hands it to the resident workflow.

#### Scenario: A real key or lost frame arrives during the hold

- **WHEN** a keyboard reports a genuine keypress or an input queue reports lost events during that hold
- **THEN** Buddy does not start the request from the affected release.
