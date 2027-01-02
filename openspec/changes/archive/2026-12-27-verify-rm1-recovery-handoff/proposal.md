## Why

Recovery must still identify both original services after a supervising process exits. A one-process inspection cannot show that an independent process can recognize that pair from a protected record.

## What Changes

- Add a bounded development rehearsal that captures the original RM1 pair and checks it from a separate process.
- Bind the record to a boot, a unique stage, a short lifetime and externally retained digest.
- Preserve all existing activation and service control boundaries.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `platform-runtime` gains an independent read-only check of a private recovery record.

## Impact

Only a temporary, opt-in Buddy example is involved. The application, service manager, notebooks, packages and production recovery selection remain unchanged.
