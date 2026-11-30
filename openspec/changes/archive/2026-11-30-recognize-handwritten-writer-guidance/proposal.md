## Why

A person making a note may want to tell Writer which parts to keep. The installed handwriting flow already reads the page, but it has no way to distinguish a drafting instruction beside an equation from the equation itself.

## What Changes

- Recognize the handwritten Writer guidance mark: a triangle inscribed in a circle, with all three corners touching the circle.
- Use the instruction visibly associated with that mark to draft the note. Keep an ordinary triangle, circle, diagram or ambiguous annotation with the source material.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `writer-drafts`: accept explicitly marked handwritten guidance from the page where the person submitted the Writer request.

## Impact

This change uses the existing handwriting and Writer paths. The mark affects how Writer drafts the requested note. The existing request still determines its source, scope and destination.
