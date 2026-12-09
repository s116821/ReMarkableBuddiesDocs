## Why
A screenshot cannot establish ownership of a conversation. Buddy already stores the notebook, page and conversation IDs. Comparing a heading adds another code path and can mistake ordinary handwriting for a conversation.

## What changes
Use the stored binding and current page identity to reopen an existing conversation. Remove the heading-image cache, matching, and the operation that adopts an unbound page. An occupied unbound page keeps its contents. A separately verified new or prepared blank page remains eligible for its existing first-use workflow.

## Impact
Reader page acquisition, the simulator and public examples change together. Existing bound conversation records and their display formats remain readable. No notebook migration is needed.
