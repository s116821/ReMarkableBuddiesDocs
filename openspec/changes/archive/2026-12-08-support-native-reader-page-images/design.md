## Context

Reader uses a normalized overview to locate handwriting and cropped images to read small marks. The simulator previously required the caller to discard the original pixels first.

## Decisions

Retain the supplied pixels and apply scenario strokes, text and status marks in the existing 768 × 1024 coordinate system. Use nearest-neighbor scaling for overlays and share Reader’s overview sampling and detail crop geometry. A scenario may use either of the two supported portrait sizes.

## Verification

Exercise the regular scenario entry point using a generated page, compare the overview and detail strips, and verify that the input file survives the run byte for byte. Use scripted model replies for the deterministic result.
