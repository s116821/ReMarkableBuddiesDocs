# Windows wired qualification continuation

The [published Manager wired guide](https://github.com/s116821/ReMarkableBuddiesDocs/blob/main/docs/manager-wired-observation.md)
covers current Windows setup and the packaged Electron and paired-browser RM2
readback. The [original connected-state result](main-connected-result.md)
records the earlier observation and explicit disconnect.

On December 3, the enrolled USB adapter was connected, but Windows selected Wi-Fi
for the tablet address. In Manager v0.42.3, **Read tablet state** showed **Wired
tablet unavailable** in both packaged Electron and the paired browser. The USB
route lookup failed before the host could open a tablet connection.
[Competing-route result and release source](https://github.com/s116821/ReMarkableBuddiesDocs/pull/13#issuecomment-7386469914)

The [remaining hardware check](tasks.md) starts with an active wired read.
Unplug and reconnect the cable, verify that Manager clears the old observation,
then explicitly reconnect. Current-composition and final documentation review
also remain open.
