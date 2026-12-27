## ADDED Requirements

### Requirement: Isolated first-generation portrait observation
Buddy SHALL recognize reMarkable 1 separately from other models. It SHALL limit first-generation screen and touch observation to the matching ARM Linux board and firmware 3.29.1.0 and validate each interface before use. Observation SHALL grant no native write, service activation, current-page or display-completion authority.

#### Scenario: Read a portrait frame
- **WHEN** the verified first-generation framebuffer reports the supported 1404 by 1872 RGB565 mode with a 2816-byte row stride
- **THEN** capture SHALL return the visible pixels in portrait order without the eight padding bytes per row or a second-generation rotation
- **AND** it SHALL reject a different device, incompatible or changing mode and short frame.

#### Scenario: Detect a lower-right hold
- **WHEN** the verified 32-slot first-generation touch controller reports a single contact on inverted axes 0 through 767 and 0 through 1023
- **THEN** the observer SHALL map seeded and streamed coordinates consistently into the visible portrait area and use the shared two-second hold and release rules
- **AND** it SHALL reject malformed coordinates, lost frames and competing contacts without emitting input.

#### Scenario: Unsupported hardware and output
- **WHEN** an unsupported profile attempts observation or a first-generation device requests generic touch, pen or modifier output
- **THEN** Buddy SHALL refuse the unsupported operation without falling through to another model's device nodes
- **AND** existing supported second-generation and Paper Pro mappings SHALL remain independent.

### Requirement: Bounded first-generation saved source preflight
An explicitly enabled development build SHALL offer an exclusive `--rm1-preflight SECONDS` command before normal Buddy runtime initialization. The command SHALL emit only fixed, content-free results. It SHALL start no service, sync, provider, document mutation or input emission. It SHALL keep the existing installed Reader admission separate.

#### Scenario: Quiet saved snapshot
- **WHEN** the operator requests zero seconds with a verified idle RM1 and a selected portrait best-fit Blank notebook page
- **THEN** Buddy SHALL check the input guard and stock session, render the bounded saved scene in memory, and verify the same saved selection, page order, visit, layout and scene around the render.
- **AND** success SHALL identify a snapshot without claiming a gesture, current view or edit authority.

#### Scenario: Physical Reader release
- **WHEN** the operator requests a wait of one through sixty seconds
- **THEN** Buddy SHALL require the shared lower-right Reader hold, release and quiet input handoff before consuming the saved scene.
- **AND** an expired wait, invalid input, changed selection, unqualified profile or failed render SHALL return no successful observation and SHALL never fall back to a snapshot.

#### Scenario: Imported ink without an explicit scene size
- **WHEN** the RM1 preflight has pinned format 2 portrait content with page size 1404 by 1872, center (0, 936) and scale 1
- **THEN** it MAY use that geometry for an ink-only scene with at least one surviving stroke when the unique version 1 SceneInfo ends immediately after the selection and both visible flags.
- **AND** it SHALL reject missing or conflicting metadata, hidden content, a missing or duplicate SceneInfo, partial size fields and contradictory geometry. Text and mixed scenes SHALL still require their own explicit scene size.
