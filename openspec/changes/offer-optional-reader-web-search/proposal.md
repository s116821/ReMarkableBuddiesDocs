## Why

Let Reader look up current information when it helps answer the question, without making a separate required lookup the default.

## What changes

- Make omitted or null Reader research policy effective Automatic on supported OpenAI configurations. Preserve explicit Required and Disabled and current per-question opt-outs.
- Offer hosted web search with automatic tool choice on the final ordinary Reader answer request. Keep recognition and Writer tool-free.
- Keep a complete handwritten question answerable without a lookup when only permission to search is unclear and research is optional.

## Capabilities

### Modified Capabilities

- `declared-research-context`: represent Automatic availability without claiming any lookup or evidence.
- `reader-analysis`: optional web search for installed ordinary Local and Shared Reader answers.
- `saved-research-policy`: effective Automatic default with the same saved declaration values.
- `saved-research-policy-companion`: describe Automatic accurately wherever Manager presents that default.

## Impact

Buddy runtime, configuration descriptions, saved-policy reporting and any Manager default labels. No new saved enum value or change to provider selection.
