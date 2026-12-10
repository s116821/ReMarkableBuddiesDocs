## Why

Someone can delete a Buddy answer page and later ask a different question from the same handwritten page. The combined preview can retain the old page-creation attempt and conversation binding, leaving the new question without an answer page.

## What Changes

A fresh hold after confirmed deletion opens a new Buddy conversation. The user keeps the old history until they explicitly delete it from the store. Future Manager discovery and deletion of orphaned histories are a separate delivery.

## Capabilities

### New Capabilities

### Modified Capabilities

- `historical-conversation-ledger` — distinguish a fresh question after deletion from continuation of an existing or interrupted exchange.

## Impact

Buddy’s installed Reader placement, conversation selection and model history are affected. The notebook and the existing conversation store remain the sources for page identity and recorded turns.
