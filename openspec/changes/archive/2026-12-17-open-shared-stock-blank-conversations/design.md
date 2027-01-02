## Context

The shared service already opens notebook pages for handwritten requests. A blank start must also work on a page with no ink file.

## Decisions

- Dispatch the released gesture before creating a model client. Check the selected document and current binding before considering its neighbor.
- Share the existing placement checks and publication logic. Prepare the keyboard and save observer only for creation and before the first swipe. A fresh binding identifies the only page eligible for a heading.
- Confirm the saved title against that page. A repeat on an existing binding preserves the page, even if its contents have been edited.
- If title output was interrupted, a later question can include the title on a still-empty page with no earlier exchange. A saved scene must match the original empty revision. If the page had no scene file and still has none, the original session and complete page order must also match.

## Risks

The stock gesture can append only at notebook end. An occupied unbound successor requires native insertion and must remain untouched. Refuse a changed selection or an unconfirmed opening without retrying an uncertain page change.
