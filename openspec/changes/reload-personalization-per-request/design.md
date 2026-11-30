## Context

Manager already saves the shared preference through Buddy’s fixed personalization commands. On the installed service, Reader keeps the preference taken at startup. The one-shot mutation command also needs the Store lease held by that service. A regression that edits JSON directly would miss half of the user’s workflow.

## Goals / Non-Goals

The user should be able to finish one answer while changing how the next one reads. Apply the same rule to a Writer note or refinement. Retain the existing setting, editor, ownership checks and fixed provider/source permissions. This change covers the ordinary active configuration. Selected data retains its own authority; a global file cannot supply a different selection’s preferences.

## Decisions

- Accept a verified save through the owner of the target configuration. The normal path must work while the service holds the Store lease. Reuse the existing guarded mutation and readback, including its size bound, expected revision and atomic replacement. The offline writer remains available when it owns the lease.
- Capture the effective preference at acceptance of each request. Keep that value through all stages, including retrieval and formatting. An edit racing request acceptance may linearize on either side. Every request accepted after acknowledgement sees the saved value unless there has been a later edit.
- Keep provider selection, routing, storage ownership and credentials fixed for the running process. Invalid or incomplete input retains the last good preference. A valid clear or disable removes its effect for the next request.
- Manager opts into the extended response on its fixed personalization invocation with `REMARKABLE_BUDDIES_PERSONALIZATION_NEXT_REQUEST=1`. Older Buddy versions ignore the variable. An older Manager omits it and receives the existing version-1 behavior, including Busy for an occupied Store. No request needs to be replayed to discover a version.
- The `next-request` disposition confirms a verified save for a compatible receiver. It does not identify an answer that has already used the change. A disk-only response keeps `unverified`; older installations may return `restart-required`. Manager uses the existing save status to communicate the distinction.

## Risks / Trade-offs

An acknowledgement can be lost after the file has changed. Manager must inspect the saved revision before offering another mutation. Two saves based on one revision can have only one winner. A process that cannot establish ownership preserves the current file and reports the existing failure. The change needs no periodic polling or extra provider call.
