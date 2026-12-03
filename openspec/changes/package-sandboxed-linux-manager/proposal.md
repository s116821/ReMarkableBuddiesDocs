## Why

The portable Manager desktop ZIP could not start Chromium's sandbox on the Ubuntu 24.04 RM1 operator host. That host has already passed the browser Manager wired read.

## What changes

- Ship a Debian package for Linux x64 in the official Linux download. Let the OS package manager install the Electron sandbox helper with its standard ownership and mode.
- Keep the existing Manager release inventory and offline inspection contract.

## Capabilities

### Modified Capabilities

- `manager-foundation` gains an installable Linux desktop package and a physical sandboxed wired-read acceptance check.
