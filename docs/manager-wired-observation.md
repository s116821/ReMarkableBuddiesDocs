# Manager wired read-only observation

The shared Manager UI reads tablet model, firmware, architecture, boot identity
and Buddy service state over direct USB on configured Linux and Windows hosts.
Follow the component [setup guide](https://github.com/s116821/RemarkableBuddiesManager/blob/main/docs/wired-observation.md)
or [Windows USB setup](https://github.com/s116821/RemarkableBuddiesManager/blob/main/docs/wired-observation.md#windows-usb-setup).

The Installed Buddy display reads a local Vellum package record and flags an
exact firmware mismatch when the observed firmware is consistent. Package
signature, executable ownership and service state have separate evidence.
Installation stays disabled.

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

The desktop and local browser helper show **Tablet not checked** before the first
read. Select **Read tablet state** to identify the attached tablet. **Disconnect**
clears its details. The browser completed this sequence over USB on a physical
reMarkable 1 running 3.28.0.172 on December 3, 2026.
[Before the first read](evidence/manager-wired-observation/before-first-read.png) ·
[After reading the RM1](evidence/manager-wired-observation/rm1-after-read.png) ·
[Manager change](https://github.com/s116821/ReMarkableBuddiesManager/pull/102)

On the Ubuntu 24.04 test host, the extracted desktop ZIP exited before opening a
window. Chromium reported that its `chrome-sandbox` helper lacked the required
ownership and permissions. If you see that error, use the browser Manager with
the local wired helper. That combination completed the USB read on the same host.
[Ubuntu 24.04 sandbox policy](https://documentation.ubuntu.com/release-notes/24.04/#unprivileged-user-namespace-restrictions)

The shipped Windows v0.41.2 browser helper and Electron observed an RM2 over
direct USB on November 25, 2026. In a later read-only check, packaged Electron
and the paired browser at Manager `c01b0e7e` both read RM2 firmware `3.29.2.1`,
showed Buddy `0.79.0_pre9-r0` recorded by Vellum, and reported the service missing
and inactive. Both showed the package's exact firmware requirement of `3.28.0.172`
as a mismatch and kept installation disabled. Broader hardware, cable and
competing-route checks remain separate. [Windows package display verification](https://github.com/s116821/ReMarkableBuddiesManager/pull/90#issuecomment-7276291370)

Observation leaves services, accounts, firmware and tablet data untouched. Release
preview and ARM package qualification have separate contracts.

See the [canonical wired observation contract](../openspec/specs/manager-wired-observation/spec.md)
and the [original Linux verification](../openspec/changes/archive/2026-10-08-manager-wired-observation/verification.md).
