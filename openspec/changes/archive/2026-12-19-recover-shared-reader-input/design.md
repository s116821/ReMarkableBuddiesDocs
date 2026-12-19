## Context

An exact file digest lets Buddy reopen an unchanged shared answer. Adding a draft changes that digest even when the previous exchange has stayed intact.

## Goals and non-goals

Support a fresh visit after a shared Reader answer has been confirmed locally, including a save that contains both the answer and a new draft. Cross-device editor transfer and recovering an unconfirmed write remain outside this change.

## Decisions

Keep a compact local comparison point after a verified answer. Bind the clean page fingerprint and character count to the original completion digest, writer, selection, binding and conversation revision. Include formatting, layout and ink. Keep these hints out of shared storage and exports.

On return, compare the current page without the possible draft span in memory. The existing shared admission checks must still recognize the exact completion on this page, in this session and at this position. The editor uses the fresh visit for the new Submit and verifies the exact input before clearing it.

## Risks and trade-offs

A missing, corrupt or stale hint must never authorize an edited scene. The existing exact-file check remains available for unchanged answers. Losing a hint leaves the page intact. A completed answer stays committed even if the cache write fails.
