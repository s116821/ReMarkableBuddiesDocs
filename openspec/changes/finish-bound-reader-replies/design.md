## Context

Buddy captures a marked source page and opens or reuses an adjacent conversation page before asking the model. Its foreground writer sends input to the page on screen, which can change while the model is answering.

## Decisions

Capture the source and destination identities once. Carry the same conversation and exchange through recognition, generation and placement. Normal navigation may revoke permission for foreground input. It cannot cancel already accepted model work. Keep explicit cancellation, service failure and source or destination conflicts distinct.

Use a page-addressed writer when the installed backend can update the original destination while another notebook is open. A foreground-only writer preserves the exact unanswered delivery against the original exchange. It must never navigate back, type into the new notebook, or announce delivery before it is confirmed. Keep any output with an uncertain prior effect separate from a write that has never been submitted.

Reader can use that saved answer when continuing the same conversation. Match the stored conversation, notebook and page when assembling bounded history. Reading it does not acknowledge a write to the tablet.

## Verification

Start a question in A and open B while the model is working. Verify B stays visible and unchanged, then return to A and read the answer once in the original exchange. Check that reopening A used the saved reply. A writer that supports updates by page ID can also demonstrate delivery while B is still open.
