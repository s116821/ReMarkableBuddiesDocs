## Context and goals

The two tablets must accept independent development runs. Distinguish hardware identity from compatibility. Check the live board and OS before opening a first-generation observation path and validate the specific Linux nodes it uses. Keep the established second-generation and Paper Pro mappings independent.

## Decisions

- Require an unambiguous hardware revision. An incompatible first-generation tablet retains its identity so an older fallback cannot select second-generation output.
- Read one visible frame from the character device. Check the exact screen mode on both sides of the read, strip padding and expand RGB565 in display order. A frame can represent an intermediate redraw or overview. It conveys no document identity or completion guarantee.
- Validate the multitouch topology, normalize the inverted raw axes once for initial and subsequent contacts, then use the shared hold and cancellation logic. Preserve the entire 32-slot range and reject invalid coordinates. Observe without exclusive grabs or generated input.
- Keep the existing model fixtures and add profile and reducer cases in CI. Device-specific fixtures exercise the hardware adapters below the simulated workflow. Avoid claiming a different simulated UI or end-to-end action.

## Risks and rollback

Firmware, input topology and modes can change. Refuse mismatches without trying other device profiles. Keep generic output constructors and diagnostic modifier emission unavailable on this device. No daemon or firmware changes are needed. Remove the temporary development executables after the trial. Live page identity, natural gesture timing, panel refresh, editor integration and installed runtime support remain separate qualification work.

## Reader preflight in a development build

A separate opt-in build feature includes an exclusive `--rm1-preflight SECONDS` command in Buddy. Dispatch it before normal configuration, providers, stores, workers and native service activation. Zero selects an explicit quiet snapshot for unattended hardware checks. Positive values up to 60 select the real Reader release and input handoff with a bounded wait. A timeout never switches to snapshot mode.

After hardware admission, keep the input guard across a stock saved-source read, an in-memory render and a matching reread. Limit the observer to the selected portrait best-fit native notebook with Blank paper. Reuse the stock metadata/session and saved scene readers privately. Expose no Notebook handle, write operation, credentials, provider request, page identifier, image or text through the command. The result qualifies only the saved source observation. It cannot distinguish the editor from overview or authorize subsequent output. The stock production constructor and its firmware requirements stay unchanged.

### Imported blank paper

The project notebook exported from 3.29.1.0 has a version 1 SceneInfo record that ends after the layer selection and two visible flags. The format 2 content pins a 1404 by 1872 portrait page, center (0, 936) and scale 1. Require those values in all four samples. Only the RM1 observation path may use this geometry when at least one live stroke remains and the ink scene ends its SceneInfo record cleanly after both flags. Never repair a partial field or override a declared size. Keep text, mixed scenes and all ordinary renderers on their existing explicit-size rules.
