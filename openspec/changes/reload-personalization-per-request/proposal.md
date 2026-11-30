## Why

A user can save a shared writing preference in Manager, but the running Buddy reads it only at startup. Editing “answer briefly” should affect the next Reader answer or Writer note, even if the old setting is still being used to finish an earlier answer.

## What Changes

- Let Manager save, disable or clear the existing preference while a compatible ordinary Buddy service is running. Keep the existing ownership, revision and readback protections for the configuration.
- Give each accepted Reader or Writer request one immutable copy of the preference. Keep an answer already in progress consistent with the preference it started with.
- Tell the user what a verified save means on compatible and older installations. A save alone cannot establish what a particular answer used.

## Capabilities

### Modified Capabilities

- `personalization-config-contract` will define how a live owner can accept a guarded save and when receivers use the new value.
- `reader-personalization` will define the preference used by an accepted question throughout recognition, retrieval and answering.
- `writer-drafts` will define the preference used for each new generation or refinement.
- `manager-personalization` will distinguish a verified saved change from its use by a request, including on older versions.

## Impact

The change touches Buddy’s preference maintenance and receiving paths, Manager’s existing preference editor and these central contracts. The existing setting remains portable. Model selection, credentials, transcript contents, learned memory and tablet firmware are outside the change.
