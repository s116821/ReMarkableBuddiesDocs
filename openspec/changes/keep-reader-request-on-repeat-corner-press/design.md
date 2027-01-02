## Context

The installed Reader starts a guarded request after a two-second hold and full release in the configured corner. During an RM2 trial, repeated corner presses interrupted the request before page insertion.

## Goals / Non-Goals

Keep one accepted Reader request running while the user repeats its trigger. Keep the existing trigger, corner, device ownership, and cancellation behavior for other input.

## Decisions

- Use the same 88-unit square for the initial hold and repeats on the 768 by 1024 input grid. This gives the finger 20 more units of travel on each axis without changing the two-second threshold or adding a release delay. Leaving the larger square still cancels the hold.
- Track repeated contact in the existing request input guard using the configured corner, one stable touch identity, and complete frames. A repeat starts inside the corner while the request is active and remains eligible only while the same single contact stays inside it. Eligibility is independent of press duration.
- Keep eligible repeats out of both cancellation and next-request recognition. If one is still down at completion, the idle recognizer must observe its full release before counting a separate hold. Use contact state and the request boundary.
- Preserve the existing interruption and integrity paths for a touch that leaves the corner, an additional contact, external pen or key input, incomplete or unknown input, and observer loss. Leave the app's owned input checks in place.

## Risks / Trade-offs

A final quiet check or a new idle observer could misclassify a held repeat. Exercise both boundaries, including out-of-corner movement or unreliable input during a repeat.
