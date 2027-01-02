## Why

The first-generation tablet uses physical page buttons in portrait orientation. Buddy already observes its touchscreen, but that does not identify the button device or establish which SDK actions could be used later.

## What Changes

- Add an exclusive development inspection for the two SDK portrait plans and the idle, retained button descriptor on RM1.
- Refuse ambiguous input, incomplete kernel responses and any touch plan. Keep all output disabled.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `tablet-io` gains a passive first-generation button check.

## Impact

The Buddy Linux development binary reuses the current SDK and input observer. Installed Reader, Writer, SDK pins and other tablets remain unchanged.
