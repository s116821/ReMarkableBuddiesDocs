## Why

A shared Buddy page can retain a submitted question, but preparing history alone leaves the user waiting for an answer.

## What Changes

Connect the submitted Reader question to the model and save the response in the same conversation. Present the exchange above the previous answer without rereading the source page.

## Capabilities

### Modified Capabilities

- `conversation-context` covers the reply after the shared editor clears its input.

## Impact

The combined Buddy service uses the existing provider, selected notebook store and page writer. The physical shortcut and initial creation of the conversation page remain separate.
