## Context

A question may be on the first, last or middle page. Only the question page supplies the model image. The larger list contains page identifiers for placement and verification.

## Goals / Non-Goals

Allow longer notebooks without fetching additional pages for the model. Leave other profiles, storage format, gestures, deadlines and history semantics unchanged.

## Decisions

Use the matching supervised editor for up to 256 originals and preserve the complete order after one insertion. A 257-page book can still reuse a bound target. Reader must refuse a further insertion before dispatch. Do not silently switch to another mechanism. Preserve older valid captures on readback.

## Risks / Trade-offs

Older consumers may reject histories with longer orders. Bundle the matching editor and client, keep rollback inputs separate and verify timing on physical hardware before claiming the larger bound is qualified.

## Verification

[OpenSDK v0.20.0](https://github.com/s116821/ReMarkableOpenSDK/releases/tag/v0.20.0) supplies the [editor and capture changes](https://github.com/s116821/ReMarkableOpenSDK/pull/97#issuecomment-7844771961) at `29aa2dea`. [Buddy #588](https://github.com/s116821/ReMarkableBuddies/pull/588#issuecomment-7845283123) pairs that source with the matching plugin. The [combined preview checks](https://github.com/s116821/ReMarkableBuddies/actions/runs/50329232578/job/155252388340) at `9fc123b3` cover placement before ordinary ink, reuse at 257 pages, refusal when a new page cannot fit and reopening exported history.

On the RM2, ask a question in the middle of a longer notebook. Confirm the conversation opens before the first provider call and repeat from the same source. Verify that both originals remain in order, the second request reuses the conversation and the answer survives reopening. Record the time from release to the page turn separately from the time spent waiting for the model.
