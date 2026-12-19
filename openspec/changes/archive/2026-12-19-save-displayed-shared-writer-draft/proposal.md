## Why

A shared Writer draft can appear on the installed conversation page, but the editor currently listens only after a Reader reply. A deliberate request to save the displayed draft cannot reach the existing shared exporter.

## What Changes

- Allow the enabled editor to receive the next message on a verified shared Writer page.
- Route a complete reviewed Save command to the existing selected export owner. Show its outcome on the same page and keep the conversation available to Reader.

## Capabilities

### Modified Capabilities

- `writer-export-flow` connects the installed editor to an explicit reviewed save.

## Impact

The tablet application reuses the bound conversation, editor clear, Worker and configured destination. No new shortcut, provider permission, stored format or Manager connection is required.
