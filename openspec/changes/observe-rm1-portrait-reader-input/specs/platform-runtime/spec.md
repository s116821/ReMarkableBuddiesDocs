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
