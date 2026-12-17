## Context

Shared notebooks use one selected document history. A local-only submission can miss earlier turns or use the wrong history after a restore.

## Decisions

- Reuse the guarded selected publication for an explicit editor submission. Keep Reader questions and reviewed Writer Save commands distinct.
- Use the original submission to identify the committed turn and the selected binding. Require the editor's matching cleared scene before handing the turn to Reader.
- Read the draft as the text added above the existing history. After clearing, compare the saved text, formatting and scene records to the page before typing.
- Supply the submitted question once and use only its own prior selected conversation as history. Keep previous ink and text in place.

## Risks

A selection can change while the editor clears input. Refuse a stale handoff without appending the question a second time or sending it to another conversation. Keep the pending submission through a stale observation so the same editor can finish on the matching clear event.

This step produces a conversation data view. It does not send a provider request, recapture the left page, render a reply or change how the editor detects Submit.
