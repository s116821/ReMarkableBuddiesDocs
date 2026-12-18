## Why

The installed shared Reader listens for a follow-up only while its original page remains open. Closing a notebook and returning to an unchanged answer should let the user continue that conversation.

## What Changes

- Restore the optional editor listener on startup and on a new visit to an unchanged, locally confirmed shared answer in the same running tablet editor.
- Use the saved page identity and current shared history, then check the new visit before accepting the next deliberate Submit.

## Capabilities

### Modified Capabilities

- `conversation-context` — continue a shared Reader exchange after leaving the page.

## Impact

The installed Buddy service uses the existing editor, visit notifications and shared conversation records. No new store, shortcut or network service.
