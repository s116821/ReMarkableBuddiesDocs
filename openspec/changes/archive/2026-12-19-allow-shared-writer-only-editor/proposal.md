## Why

Turning Reader off prevents the installed shared editor from starting or accepting a note request, even when Writer is enabled. The existing shared conversation already contains the material Writer needs.

## What Changes

- Allow Writer to use the installed editor in an existing shared conversation when Reader is off.
- Keep Reader work disabled. A reading question gets an explanation in the same conversation.
- Keep handwritten Reader admission, the stock Reader interface and external saves separate.

## Capabilities

### Modified Capabilities

- `conversation-context` covers typed Writer requests with Reader disabled.

## Impact

Buddy checks the current shared settings at startup and Submit. The existing document, editor, keyboard, save and service checks still apply. This change adds no gesture, shortcut, format, provider or network service.
