## Context

[Installed startup](https://github.com/s116821/ReMarkableBuddies/blob/eda5a43cb6c244862bf39743ec8df19dae11e22c/src/reader_runtime.rs#L492-L537) and the [installed editor](https://github.com/s116821/ReMarkableBuddies/blob/eda5a43cb6c244862bf39743ec8df19dae11e22c/src/workflow/orchestrator/stock_reader/selected/typed/reply.rs#L326-L359) both open a Reader-only policy. The existing follow-up router can already recognize note requests and decline reading questions without producing an answer.

## Decisions

- Check effective settings after resolving the selected document. Allow the installed shared editor when either module is enabled. Keep the Reader check for input-only profiles, stock Reader requests, handwritten Reader releases and Reader answer publication.
- Use the existing editor and its configured shortcut. Require the same bound conversation, current page, visit and saved question. Keep stale and disabled submissions out of the model path.
- Route a typed message once. When Reader is off, keep its answer path closed even if the router returns an answer. Allow an explicit note and subsequent revision. Only the existing reviewed Save flow may export.

## Verification

Exercise Writer-only typing in the existing hosted shared scenario and keep the disabled Reader check. The installed tablet and tablet-owned shared provider still require independent qualification.
