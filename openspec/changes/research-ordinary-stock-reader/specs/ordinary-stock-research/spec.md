## ADDED Requirements

### Requirement: Ordinary stock Reader honors the saved research policy

The ordinary stock Reader SHALL evaluate the accepted configured research policy using the current handwritten request's verified internet intent after confirming the adjacent Buddy conversation. It SHALL keep the current request, bounded conversation context, admitted memory, captured source image, and accepted personalization associated with the original exchange.

#### Scenario: Research required on an ordinary stock notebook page

- **WHEN** the user requests an answer and the saved policy requires research without an explicit no-internet instruction
- **THEN** Reader SHALL use the existing approved lookup and answer handoffs, include the bounded research evidence in the final answer request, and retain the reply on the original conversation.
- **AND** the source association and attachment SHALL point to the exact saved stock image belonging to the request and the bound notebook on current and historical readback.

#### Scenario: Research is disabled or explicitly refused

- **WHEN** the accepted policy disables research or the verified current handwritten request explicitly forbids internet use
- **THEN** the usual recognition and answer calls SHALL proceed without lookup or search credential resolution.

#### Scenario: Required research or the approved provider is unavailable

- **WHEN** required research cannot be completed through the approved handoff
- **THEN** Reader SHALL retain the verified question and use the existing canned failure reply on the same page when it can still safely write there.
