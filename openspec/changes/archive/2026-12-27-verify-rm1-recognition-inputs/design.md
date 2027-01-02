## Context

The approved two-page ink fixture supplies a saved portrait page. The existing RM1 snapshot and physical release commands already check the tablet profile, quiet input, editor session, document, page order, visit, layout and saved scene before and after rendering.

## Goals / Non-Goals

Exercise initial request preparation for Reader alone and for the default shared Reader/Writer route on the actual tablet. Exclude provider execution, account configuration, history, learned handwriting, page effects and exports. Do not infer foreground identity or recognition quality from the saved scene.

## Decisions

1. Reuse the same Blank pixel conversion, overview and strip builder and encoding as the ordinary selected Reader. Build the images once. Decode each encoded PNG, check its dimensions and compare each detail image against the corresponding native rows starting at 0, 562 and 1124. This catches swapped or duplicated strips even when all three have the right dimensions.
2. Give the existing request builder a local receiver with no provider. Each pass must reset once and deliver the appropriate prompt followed by the four encoded views in their original order. Check both routes separately and refuse extra content, missing parts or execution.
3. Keep preparation entirely within the existing source observations. Preserve the separate gesture deadline. The external supervisor bounds total trial time and checks the original files and screen afterward.

## Risks / Trade-offs

Image processing uses extra time and memory on the first-generation device. Measure the real path with an idle snapshot before a physical trial. A change during preparation invalidates the observation. The receiver checks request structure and does not interpret the model prompt or recognize the page.

## Migration Plan

No installed migration. The two fixed success reports gain a view count and prepared routes. Refusal and idle timeout stay content-free.
