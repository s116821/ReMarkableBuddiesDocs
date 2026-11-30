## Context

Manager already saves the shared preference through Buddy’s fixed personalization commands. On the installed service, Reader keeps the preference taken at startup. The one-shot mutation command also needs the Store lease held by that service. A regression that edits JSON directly would miss half of the user’s workflow.

## Goals / Non-Goals

The user should be able to finish one answer while changing how the next one reads. Apply the same rule to a Writer note or refinement. Retain the existing setting, editor, ownership checks and fixed provider/source permissions. This change covers the ordinary active configuration. Selected data retains its own authority; a global file cannot supply a different selection’s preferences.

## Decisions

- Accept a verified save through the owner of the target configuration. The normal path must work while the service holds the Store lease. Reuse the existing guarded mutation and readback, including its size bound, expected revision and atomic replacement. The offline writer remains available when it owns the lease.
- Capture the effective preference at acceptance of each request. Keep that value through all stages, including retrieval and formatting. An edit racing request acceptance may linearize on either side. Every request accepted after acknowledgement sees the saved value unless there has been a later edit.
- Keep provider selection, routing, storage ownership and credentials fixed for the running process. Invalid or incomplete input retains the last good preference. A valid clear or disable removes its effect for the next request.
- A verified disk save and an answer using that save are separate observations. Manager reports the former at save time. Keep older installations compatible and use existing controls.

## Risks / Trade-offs

An acknowledgement can be lost after the file has changed. Manager must inspect the saved revision before offering another mutation. Two saves based on one revision can have only one winner. A process that cannot establish ownership preserves the current file and reports the existing failure. The change needs no periodic polling or extra provider call.
