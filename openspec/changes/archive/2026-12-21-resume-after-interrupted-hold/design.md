## Decision

Return an empty selection when an otherwise successful poll finds conflicting input. Drop both observers before listening again because the first may already be filtering repeated corner touches for an active request. A new observer ignores contacts already down. The first release cannot be replayed.

Keep the current handling of repeated same-corner contacts, Undo and Redo, startup clock selection, progress callbacks and input loss. No delay or request retry is needed.

## Verification

Exercise mixed input and both sides of the observer handoff, then accept an independent gesture in the same wait. Distinguish real device errors from conflicting input. This is a source regression check. It cannot establish why a particular tablet gesture failed.
