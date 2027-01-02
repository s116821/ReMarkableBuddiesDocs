## ADDED Requirements

### Requirement: Resident request interruption reports one fixed category

The active resident input guard SHALL record only the first interruption category as observed action, nonquiet contact or input loss. The diagnostic SHALL omit raw events and user content. A later observer failure SHALL still take the existing integrity-loss path.

#### Scenario: Active input changes after observed insertion

- **WHEN** the original insertion receipt is retained and only passive device packets arrive
- **THEN** ordinary guarded observation continues. Real input, incomplete contact or observer loss stops it and retains the original receipt without another insertion or a claim of visible output.

Source: [resident request diagnostics](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/device/request_input.rs#L234-L294) and [post-insertion observation](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/workflow/resident_source.rs#L2448-L2483).
