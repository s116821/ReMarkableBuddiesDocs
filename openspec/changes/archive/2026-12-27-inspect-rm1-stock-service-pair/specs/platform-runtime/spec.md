## ADDED Requirements

### Requirement: Passive first-generation service inspection
The Linux RM1 development observation build SHALL offer an exclusive `--rm1-inspect-services` command before ordinary startup. It SHALL only inspect the already loaded stock editor and sync companion, without starting, stopping or loading a service, changing a file, reading any notebook, activating a provider or granting launch authority.

#### Scenario: Stable original pair
- **WHEN** both units are active on the verified RM1 firmware and kernel, the pinned files and running images match, and the broker identifies the same live companion
- **THEN** the command SHALL report a fixed, content-free success only after rechecking both process groups, identities, policy, files and owner within a bounded observation interval.

#### Scenario: Uncertain observation
- **WHEN** any required unit is unloaded, missing or changed, or the platform, running process, artifact, broker ownership or deadline check fails
- **THEN** the command SHALL return only a fixed refusal without loading the missing unit or falling back to the RM2 profile.
- **AND** ordinary installed service and recovery admission SHALL remain unchanged.
