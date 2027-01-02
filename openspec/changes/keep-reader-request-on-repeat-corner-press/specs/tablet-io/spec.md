## MODIFIED Requirements

### Requirement: Corner hold trigger
The shared history-capable input path SHALL recognize one continuous contact that stays inside the configured corner of the virtual 768 by 1024 screen after a continuous two-second hold and full release. A point is inside the corner when its distance from each of the two selected edges is less than 88 virtual units. The same boundary SHALL apply to the initial hold, repeats during an active request and the legacy fallback. The legacy fallback SHALL retain its slot-zero two-second trigger. Both paths SHALL evaluate complete input frames and support stationary holds without new position events. Reader admission SHALL use guarded conditional overlay dismissal instead of an unconditional tap. Source: src/device/interaction.rs; src/device/native_history.rs; src/device/touch.rs; src/device/trigger_dismiss.rs.

#### Scenario: Stationary hold
- **WHEN** a valid single contact stays in the selected corner for two seconds and releases
- **THEN** the shared path recognizes Reader once without requiring movement; a positively absent overlay receives no tap, a qualified known panel receives one guarded outside-panel tap, and unknown or failed dismissal stops admission.

#### Scenario: A finger settles near the edge of the target
- **WHEN** a single lower-right contact starts at (738, 990), settles at (690, 946) without leaving the corner, and releases after two seconds
- **THEN** the shared path recognizes Reader once on release. The same movement during a request leaves that request running without queuing another.

#### Scenario: Contact ends or exits
- **WHEN** contact ends before two seconds or its complete frame leaves the trigger region
- **THEN** the hold is canceled and a later valid hold starts fresh.

#### Scenario: Legacy fallback
- **WHEN** the shared native history observer is unavailable
- **THEN** the existing slot-zero polling trigger remains available at its two-second threshold, without native history ownership; this does not bypass conditional dismissal checks.

### Requirement: Resident request interruption reports one fixed category

The active resident input guard SHALL record only the first interruption category as observed action, nonquiet contact or input loss. The diagnostic SHALL omit raw events and user content. A later observer failure SHALL still take the existing integrity-loss path.

#### Scenario: Active input changes after observed insertion

- **WHEN** the original insertion receipt is retained and only passive device packets or eligible Reader corner repeats arrive
- **THEN** ordinary guarded observation continues. Unrelated user input, incomplete contact or observer loss stops it and retains the original receipt without another insertion or a claim of visible output.

Source: [resident request diagnostics](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/device/request_input.rs#L234-L294) and [post-insertion observation](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/workflow/resident_source.rs#L2448-L2483).

## ADDED Requirements

### Requirement: Repeated corner presses leave the active Reader request running

After the installed Reader accepts the existing two-second hold and full release, one physical touch that starts in the configured Reader corner and stays there as the sole contact SHALL leave the accepted request running. This applies to short presses and holds, and to repeated presses released in sequence. Buddy SHALL consume each eligible repeat without starting or queuing another request. A repeat held across completion SHALL remain consumed through its full release. A later separate hold SHALL use the existing trigger requirements.

The repeated-contact exception SHALL require known contact identity and position from complete frames. Movement out of the corner, additional contacts, unrelated pen or key input, partial or unknown input, and observer loss SHALL follow their existing handling. Existing ownership checks for app-generated input SHALL apply.

#### Scenario: Repeated presses during a released request

- **WHEN** a Reader request is active and the user makes successive single-finger taps or holds that start and stay in its configured corner
- **THEN** Buddy continues the original request with zero additional requests or page openings attributable to the repeats.

#### Scenario: A repeat remains down when the request finishes

- **WHEN** a qualifying repeat spans request completion and is then released
- **THEN** Buddy treats the full contact as part of the finished request. A subsequent separate qualifying hold and release can start the next request.

#### Scenario: Other input arrives during a repeat

- **WHEN** the touch leaves the corner, another contact or unrelated pen or key input arrives, or a frame or observer becomes unreliable
- **THEN** Buddy applies the existing interruption or integrity behavior. The corner repeat grants no authority to continue past that check.

Source: REM-63 and REM-40 Reader behavior, including [released Reader input](https://github.com/s116821/ReMarkableBuddies/blob/5df678aa5b27b51c2d01e01219f7b789eda87369/src/device/request_input.rs#L65-L115).
