# Manager wired read-only observation

The shared Manager UI reads tablet model, firmware, architecture, boot identity
and Buddy service state over direct USB on configured Linux and Windows hosts.
Follow the component [setup guide](https://github.com/s116821/RemarkableBuddiesManager/blob/main/docs/wired-observation.md)
or [Windows USB setup](https://github.com/s116821/RemarkableBuddiesManager/blob/main/docs/wired-observation.md#windows-usb-setup).

The shipped Windows v0.41.2 browser helper and Electron both observed an RM2 over
direct USB on November 25, 2026. That release predates the Installed Buddy package
display. The newer display reads a local Vellum package record and flags an exact
firmware mismatch when the observed firmware is consistent. Package signature,
executable ownership and service state have separate evidence. Installation stays
disabled.

The host verifies the USB device and on-link route, binds the connection to the
selected interface, and verifies the SSH host-key pin before authentication.
Reads have a deadline, byte limits and fixed file paths. Package observation
reads the database without launching Vellum.

Electron exposes narrow observation and cancel actions to its UI. The browser
requires a user-launched loopback helper. Choose **Read tablet state** after host
setup. Successful observations refresh automatically. A failed read, an identity
change or cancellation clears the current state and requires explicit reconnection.

Local fixtures cover trust, bounded reads, cancellation, identity invalidation
and both hosts. Linux RM1 read-only observation was verified on October 8, 2026.
The Windows RM2 observation applies to that host and connection. Broader hardware,
cable and competing-route checks remain separate.

Observation leaves services, accounts, firmware and tablet data untouched. Release
preview and ARM package qualification have separate contracts.

See the [canonical wired observation contract](../openspec/specs/manager-wired-observation/spec.md)
and the [original Linux verification](../openspec/changes/archive/2026-10-08-manager-wired-observation/verification.md).
