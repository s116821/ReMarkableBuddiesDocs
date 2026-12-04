## Why

The portable Manager desktop ZIP could not start Chromium's sandbox on the Ubuntu 24.04 RM1 operator host. That host has already passed the browser Manager wired read.

## What changes

- Publish `manager-linux-x64.deb` beside the portable ZIPs on the official Manager release. Let the OS package manager install the Electron sandbox helper with its standard ownership and mode.
- Preserve the portable manifest and completion marker. Verify the separately downloaded installer against the bytes built and inspected in CI.

## Capabilities

### Modified Capabilities

- `manager-foundation` gains an installable Linux desktop package and a physical sandboxed wired-read acceptance check.
