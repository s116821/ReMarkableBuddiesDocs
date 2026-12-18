## Why

After showing a typed question, the editor already listens for the next Submit. A separate status request on that connection would end the wait.

## What Changes

- Offer Working… beside the heading while Buddy waits for a typed Reader response.
- Keep the existing Submit action available even when the label does not fit.

## Capabilities

### Modified Capabilities

- `reader-progress` covers progress during a typed follow-up.

## Impact

The combined preview needs a matching Qt editor and SDK. The ordinary idle shortcut, saved text and model request stay unchanged.
