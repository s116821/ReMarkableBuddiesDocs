## Context

A question may be on the first, last or middle page. Only the question page supplies the model image. The larger list contains page identifiers for placement and verification.

## Goals / Non-Goals

Allow longer notebooks without fetching additional pages for the model. Leave other profiles, storage format, gestures, deadlines and history semantics unchanged.

## Decisions

Use the matching supervised editor for up to 256 originals and preserve the complete order after one insertion. A 257-page book can still reuse a bound target. Reader must refuse a further insertion before dispatch. Do not silently switch to another mechanism. Preserve older valid captures on readback.

## Risks / Trade-offs

Older consumers may reject histories with longer orders. Bundle the matching editor and client, keep rollback inputs separate and verify timing on physical hardware before claiming the larger bound is qualified.
