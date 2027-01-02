## Why

If the model fails after Buddy shows a typed question in a shared notebook, the page can stop at the question. The person reading it cannot tell whether another message will work.

## What Changes

- Show the existing short failure reply under the question on a confirmed provider failure or unusable response.
- Keep the question and failure together in history and accept a new message after the page has saved. Do not resend the failed request.

## Capabilities

### Modified Capabilities

- `conversation-context` covers an unsuccessful shared follow-up and the next deliberate submission.

## Impact

This concerns the installed shared editor. The local Reader already has a failure reply. No new shortcut, network request or connection setting is needed.
