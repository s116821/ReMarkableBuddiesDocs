## Context and goals

The two tablets must accept independent development runs. Distinguish hardware identity from compatibility. Check the live board and OS before opening a first-generation observation path and validate the specific Linux nodes it uses. Keep the established second-generation and Paper Pro mappings independent.

## Decisions

- Require an unambiguous hardware revision. An incompatible first-generation tablet retains its identity so an older fallback cannot select second-generation output.
- Read one visible frame from the character device. Check the exact screen mode on both sides of the read, strip padding and expand RGB565 in display order. A frame can represent an intermediate redraw or overview. It conveys no document identity or completion guarantee.
- Validate the multitouch topology, normalize the inverted raw axes once for initial and subsequent contacts, then use the shared hold and cancellation logic. Preserve the entire 32-slot range and reject invalid coordinates. Observe without exclusive grabs or generated input.
- Keep the existing model fixtures and add profile and reducer cases in CI. Device-specific fixtures exercise the hardware adapters below the simulated workflow. Avoid claiming a different simulated UI or end-to-end action.

## Risks and rollback

Firmware, input topology and modes can change. Refuse mismatches without trying other device profiles. Keep generic output constructors and diagnostic modifier emission unavailable on this device. No daemon or firmware changes are needed. Remove the temporary development executables after the trial. Live page identity, natural gesture timing, panel refresh, editor integration and installed runtime support remain separate qualification work.
