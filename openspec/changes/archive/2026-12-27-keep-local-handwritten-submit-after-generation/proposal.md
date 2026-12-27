## Why

A typed follow-up on a saved handwritten question can reach the Local editor listener while Buddy stores the answer. The Local typed-question contract covers this window, but the handwritten-question path also needs to consume an already queued Submit before displaying the earlier answer.

## What Changes

- Extend the Local queued Submit check to the existing listener on a verified saved handwritten question.
- Keep the generated answer available to the next request with delivery unconfirmed when the follow-up replaces its page write.
- Preserve the existing behavior during provider progress, on failure and on cancellation.

## Capabilities

### Modified Capabilities

- `conversation-context` covers a queued typed Submit after either a typed or handwritten Local Reader question.

## Impact

Installed Local Reader and the existing typed follow-up listener. Shared Reader, navigation and gestures retain their current behavior.
