## Context

A failed USB adapter can be missing from the Windows IP interface inventory even while Plug and Play still sees it. The protected wired profile already identifies the USB device instance.

## Decisions

Use Configuration Manager to query that exact instance with normal, present-device lookup when the first wired connection check returns disconnected. Report a start failure only when Windows supplies `DN_HAS_PROBLEM` and `CM_PROB_FAILED_START` and the connection watcher has observed no change. The observation contains no tablet data. A missing instance, different problem, or inconclusive query keeps the existing connection result.

The helper and its bundled UI exchange a fixed failure label. The check belongs to **Read tablet state**. A successful connection and other Manager operations use their existing paths.
