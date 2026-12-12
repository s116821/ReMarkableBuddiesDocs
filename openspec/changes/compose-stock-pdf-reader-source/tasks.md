## Implementation

- [x] Capture and composite the admitted original PDF and saved scene through the common stock Reader path.
- [x] Preserve page-opening order and refuse unsupported or ambiguous source layouts.

## Verification

- [x] Exercise an annotated input through the stock source consumer and verify the original assets remain intact.
- [x] Verify the candidate with the normal ARM toolchain.
- [ ] Verify the paired review revisions with the ordinary hosted checks.
- [ ] Verify printed-to-ink registration once with a matched annotated source and stock frame on the matching RM2 firmware. The geometry is shared by both storage modes.
- [ ] Verify a normal Reader reply in each storage mode before enabling the path in ordinary builds.

The offline stock source regression invokes the normal saved metadata and scene
reader, full raster compositor and recognition input builder. It selects original
PDF page two by redirect, verifies the printed square and saved pen marks in
one raster, verifies both source files, and rejects rotated, custom-fit,
duplicate-redirect and changed-file cases. Existing saved-selection and
recognition handoff regressions also pass. The paired scene and two-page PDF
are a synthetic annotation pairing using retained project inputs. The
physical RM1 comparison established printed bounds only.

The stock PDF feature also compiled and linked the Buddy binary for ARMv7
hard-float with Rust 1.99.1 in the pinned release cross image. The ordinary
installed feature set does not select Hayro. This build check carries no
installation or device qualification.
