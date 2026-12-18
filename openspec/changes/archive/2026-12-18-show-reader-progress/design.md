## Context

A bound conversation page can already present the interpreted question before the model answers. Writing and deleting a second status line would change persisted text, complicate undo and risk overwriting a user edit.

## Goals / Non-Goals

Use a non-editable status beside the heading during composition. This change adds no gesture, animation, polling, source-page marks, request delay or new provider call.

## Decisions

Reader starts the answer request before offering feedback on a bound destination with a displayed question. Research and composition share one nonblocking write to the active editor connection under the original request deadline and input checks. Reader neither opens a connection solely for progress nor waits for a display reply. The editor resolves the same document and page before drawing. Its peer connection and the editor visit own the item.

Completion, interruption or departure retires the indication. The editor's existing idle timeout can also remove it during a long request. Reader reconnects before delivering the answer so the optional connection cannot block normal delivery. A refusal or unavailable space leaves the same guarded answer path available.

## Risks / Trade-offs

This is best-effort feedback. A missing or offscreen header can leave the question alone visible. Hosted checks cover the status lifetime. Its appearance on e-ink needs a normal physical Reader turn.

## Verification

The [editor change](https://github.com/s116821/ReMarkableOpenSDK/pull/96) merged at `94f12b2e`. [SDK checks](https://github.com/s116821/ReMarkableOpenSDK/actions/runs/50319804648) covered matching and mismatched pages, navigation, the next request and disconnection. The [Reader change](https://github.com/s116821/ReMarkableBuddies/pull/587) merged into the preview at `5be04443`. The [combined workflow](https://github.com/s116821/ReMarkableBuddies/actions/runs/50322404175) exercises a handwritten turn with progress available or refused and checks the final answer independently.

On the tablet, submit one handwritten question. Check the order of the page turn, interpreted question, temporary status and answer. Reopen the page to confirm that the status was never saved. A short reply may finish before the display refreshes.
