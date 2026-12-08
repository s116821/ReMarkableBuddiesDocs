## ADDED Requirements

### Requirement: Portrait RM2 image input

Reader scenarios SHALL accept page images of 768 × 1024 and 1404 × 1872 pixels. They SHALL use a 768 × 1024 overview for page actions and retain the input resolution for the three overlapping model detail strips. Scenario text and strokes SHALL use the same overview coordinates at both resolutions. Running a scenario SHALL preserve its source image file.

#### Scenario: Handwriting smaller than an overview pixel

- **WHEN** a Reader scenario loads a 1404 × 1872 page with a small mark
- **THEN** the overview uses Reader’s nearest-neighbor sampling and each detail strip covering the mark preserves its source pixels.

#### Scenario: Existing scenario coordinates

- **WHEN** text or a stroke is drawn on a page at either supported size
- **THEN** it appears in the same overview position and the corresponding area of the model detail strips.

#### Scenario: Unsupported input size

- **WHEN** a scenario supplies a page image of another size
- **THEN** loading reports the supported dimensions before the first model request.

#### Scenario: Output would replace a source image

- **WHEN** a report or rendered page would overwrite an input image, including through a file link
- **THEN** the Reader command refuses before contacting the model and preserves the input.
