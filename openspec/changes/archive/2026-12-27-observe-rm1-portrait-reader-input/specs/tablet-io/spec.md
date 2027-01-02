## MODIFIED Requirements

### Requirement: Device selection
Buddy SHALL recognize the exact hardware revision lines `reMarkable1 1.0`, `reMarkable2 1.0` and `ferrari 1.0` as RM1, RM2 and Paper Pro respectively. Unrecognized revisions and conflicting evidence of an RM1 board on a different model SHALL refuse generic device output and screenshot capture. Unqualified RM1 firmware SHALL retain RM1 identity without observation access.

#### Scenario: Linux input selection
- **WHEN** RM2 is detected
- **THEN** pen input uses /dev/input/event1 and touch uses /dev/input/event2.
- **AND** Paper Pro instead selects event2 for pen and event3 for touch.

#### Scenario: Unknown or first-generation output
- **WHEN** a device has an unknown revision or identifies as RM1
- **THEN** generic touch, pen and keyboard writers SHALL be unavailable and no RM2 device path SHALL be selected by default.
- **AND** an offline declaration of RM2 swipe geometry SHALL use its explicit model independently of the host without opening a device.

### Requirement: Screenshot layout and ambiguity handling
RM2 SHALL select four-byte BGRA for IMG_VERSION major/minor at least 3.24 and the legacy two-byte layout otherwise. Missing or malformed RM2 version fields SHALL error. RM2 and Paper Pro capture SHALL read xochitl process memory and reject missing or ambiguous modern RM2 allocations. The verified RM1 observer SHALL read only the visible portrait area from the framebuffer device and refuse a process-bound capture request. Source: src/device/screenshot.rs rm2_uses_bgra/find_rm2_bgra_allocation/take_screenshot.

#### Scenario: Modern RM2 allocation
- **WHEN** modern RM2 capture searches anonymous writable mappings
- **THEN** it searches page-aligned addresses where the complete allocation fits, requires exactly one matching 32-bit mmap allocation header for 1404 by 1872 by four bytes, and reads pixels after the eight-byte header.

#### Scenario: Merged memory mappings after restart
- **WHEN** a valid framebuffer allocation is inside a merged anonymous mapping rather than at its start
- **THEN** discovery finds its validated header without a fixed address or historical-offset fallback.
- **AND** missing, malformed, truncated and multiple matching allocations are not accepted as a unique framebuffer.

#### Scenario: Native detail and overview
- **WHEN** modern RM2 pixels are encoded
- **THEN** neutral-preserving luminance from the BGR channels supplies full-range grayscale in portrait 1404 by 1872 without legacy rotation, retaining text contrast in colored highlights.
- **AND** the API provides a 768 by 1024 overview plus three overlapping full-width native-detail strips.

#### Scenario: Legacy and Paper Pro branches
- **WHEN** another implemented capture branch is selected
- **THEN** legacy RM2 uses its existing conversion/rotation/flip and Paper Pro uses its existing four-byte 1632 by 2154 path.
- **AND** presence of these paths does not establish hardware compatibility for every firmware.

#### Scenario: Colored highlighter pixels
- **WHEN** modern RM2 native pixels contain a yellow highlight over printed text
- **THEN** grayscale conversion uses (77R+150G+29B+128)>>8, preserving neutral values exactly and keeping yellow background lighter than black text.

#### Scenario: First-generation screenshot
- **WHEN** the supported RM1 observer captures a frame
- **THEN** the native PNG SHALL contain the visible 1404 by 1872 pixels in display order and the overview SHALL contain 768 by 1024 pixels.
- **AND** the capture SHALL reject an explicit RM2 process binding.

### Requirement: Corner hold trigger
The shared history-capable input path SHALL recognize one stationary contact in the configured corner of the virtual 768 by 1024 screen using the existing 88-unit threshold and strict comparisons after a continuous two-second hold and full release. Supported legacy writers SHALL retain their slot-zero two-second trigger. The RM1 observer SHALL never select a fallback writer or perform overlay dismissal. Both paths SHALL evaluate complete input frames and support stationary holds without new position events. Reader admission SHALL use guarded conditional overlay dismissal instead of an unconditional tap. Source: src/device/interaction.rs; src/device/native_history.rs; src/device/touch.rs; src/device/trigger_dismiss.rs.

#### Scenario: Stationary hold
- **WHEN** a valid single contact stays in the selected corner for two seconds and releases
- **THEN** the shared path recognizes Reader once without requiring movement; a positively absent overlay receives no tap, a qualified known panel receives one guarded outside-panel tap, and unknown or failed dismissal stops admission.

#### Scenario: Contact ends or exits
- **WHEN** contact ends before two seconds or its complete frame leaves the trigger region
- **THEN** the hold is canceled and a later valid hold starts fresh.

#### Scenario: Legacy fallback
- **WHEN** the shared native history observer is unavailable
- **THEN** the existing slot-zero polling trigger remains available at its two-second threshold, without native history ownership; this does not bypass conditional dismissal checks.

#### Scenario: RM1 corner boundaries
- **WHEN** a single contact reaches the lower-right corner on RM1
- **THEN** the virtual coordinates SHALL satisfy x greater than 680 and y greater than 936, corresponding to raw coordinates 0 through 86 on each inverted axis.

### Requirement: Coordinate and output assumptions
Input and workflow operations SHALL use virtual portrait coordinates 768 by 1024 with device-specific transformations; RM1 maps raw touch coordinates to (767 − x, 1023 − y), RM2 touch Y is inverted and Paper Pro touch is directly scaled. On supported output profiles, pen and keyboard output SHALL use Linux input injection, not direct native document edits. Source: src/device/touch.rs virtual_to_input; src/device/pen.rs; src/device/keyboard.rs.

#### Scenario: Body text output
- **WHEN** a Q&A is written
- **THEN** the keyboard selects body style with Ctrl+3 and emits supported character key events, including the special caret handling in string_to_keypresses.

#### Scenario: Coverage boundary
- **WHEN** assessing compatibility
- **THEN** the recorded RM2 3.28.0.172 portrait evidence is distinguished from untested human gestures, other orientations, reboot behavior and Paper Pro hardware; non-Linux stubs are not a faithful simulator.
