## ADDED Requirements

### Requirement: Real Reader requires a qualified RM1 profile

The real Reader backend SHALL refuse an identified reMarkable 1 before opening
touch, pen or framebuffer acquisition while its dedicated profile is
unqualified. Passive SDK display reads SHALL NOT enable this backend.

#### Scenario: RM1 has no qualified capture and navigation profile

- **WHEN** the kernel identifies the device as a reMarkable 1 and the real Reader backend is requested
- **THEN** Buddy returns an unsupported-profile error before opening hardware inputs or using a legacy RM2 framebuffer path.

#### Scenario: Offline operation on an RM1

- **WHEN** an existing offline maintenance or handwriting command is requested on an RM1
- **THEN** that command keeps its existing entry point and does not construct the real Reader backend.
