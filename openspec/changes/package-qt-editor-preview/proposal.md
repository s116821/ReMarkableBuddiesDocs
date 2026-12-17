## Why

On RM2 3.29.2.1 a question in the middle of a notebook needs a conversation
page of its own. Swiping to an ordinary neighbor would displace its content.
The earlier installed package targets a different editor and sync process.

## What Changes

- Offer an explicit development package using the matching OpenSDK Qt plugin.
- Keep the installed supervisor, recovery service and existing Reader workflow.
- Pin the firmware, application components and companion to one compatible set.

## Impact

- Affected specs: reader-answer-pages
- Affected code: Buddy resident packaging, startup and stock recovery
- Existing packages retain their current selection and startup behavior.
