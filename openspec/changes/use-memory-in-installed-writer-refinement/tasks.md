## Implementation

- [x] Use the admitted local memory provider for a queued refinement of the current draft. Retain Writer ownership through publication and placement.
- [x] Preserve disabled and empty behavior, exclude development-plan requests, and check incompatible memory before claiming an installed request.
- [x] Cover the installed refinement in [Buddy CI](https://github.com/s116821/ReMarkableBuddies/actions/runs/45394849140/job/138447893135) and validate the subject-memory spec. A mismatched store leaves the request available. With the correct store, Writer uses the same draft and source and passes the saved fact to the model once.

[Buddy #186](https://github.com/s116821/ReMarkableBuddies/pull/186) is included in [Buddy #423](https://github.com/s116821/ReMarkableBuddies/pull/423). The [installed refinement check](https://github.com/s116821/ReMarkableBuddies/blob/761e064e0b8c3a3b554aa7562d42208c039fc494/src/workflow/resident_source/tests/installed_writer_memory.rs#L188-L274) verifies draft storage with a controlled model. It stops before physical page output.

## Tablet verification

- [ ] On a tablet running this change, refine the current draft using a distinctive fact saved for that document. Leave the fact out of the draft and refinement prompt, then check that the revised note on screen uses it in the same conversation.
