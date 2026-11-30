## Context

Manager already saves the shared preference through Buddy’s fixed personalization commands. On the installed service, Reader keeps the preference taken at startup. The one-shot mutation command also needs the Store lease held by that service. A regression that edits JSON directly would miss half of the user’s workflow.

## Goals / Non-Goals

The user should be able to finish one answer while changing how the next one reads. Apply the same rule to a Writer note or refinement. Live editing applies to an existing saved configuration held by the ordinary Linux service. The first save on a default installation still uses its existing setup flow. Legacy Drive sync and selected notebook or memory configurations retain their existing ownership rules. The setting, editor and provider permissions stay the same.

## Decisions

- Accept a verified save through the owner of the target configuration. The normal path must work while the service holds the Store lease. Reuse the existing guarded mutation and readback, including its size bound, expected revision and atomic replacement. The offline writer remains available when it owns the lease.
- The live owner publishes an immutable preference after verifying the saved bytes. A request takes the latest published value at acceptance and keeps it until it finishes. Opening a conversation does not require rereading the file or waiting for a save. If a request begins during a save it may use the preceding preference. Every request accepted after acknowledgement sees the saved value unless there has been a later edit.
- Keep provider selection, routing, storage ownership and credentials fixed for the running process. Only a verified preference-only write by the same owner can advance an in-flight operation’s configuration revision. An unrelated file replacement keeps the original refusal. A valid clear or disable removes the preference for the next request.
- Manager opts into the extended response on its fixed personalization invocation with `REMARKABLE_BUDDIES_PERSONALIZATION_NEXT_REQUEST=1`. Older Buddy versions ignore the variable. An older Manager omits it and receives the existing version-1 behavior, including Busy for an occupied Store. No request needs to be replayed to discover a version.
- Manager displays `next-request` when the running Buddy verifies the save and publishes the preference. A successful `unverified` reply confirms only the saved file. The offline writer returns `restart-required`, as do older installations after a successful write. Manager reports each outcome through its existing save status.

## Risks / Trade-offs

An acknowledgement can be lost after the file has changed. Manager must inspect the saved revision before offering another mutation. Two saves based on one revision can have only one winner. A process that cannot establish ownership preserves the current file and reports the existing failure. The change needs no periodic polling or extra provider call.
