# reader-progress

## Purpose

Keep the source page unchanged and show temporary response status on the selected Buddy conversation without adding it to the saved text.

## Requirements

### Requirement: Safe visible activity

Reader SHALL leave the source page unchanged during request feedback. It SHALL use no staged triangles, circles, spokes, failure marks, status erasure or tool-style leases. Provider progress callbacks SHALL preserve input and cancellation handling without editing documents or adding cadence waits. Diagnostic events alone SHALL NOT count as visible feedback.

#### Scenario: Pending or completed model work

- **WHEN** proposal or independent verification is pending, finishes or fails
- **THEN** the source page receives no feedback input and Reader adds no status delay or change to the question, answer or cancellation policy

#### Scenario: Existing corner ink

- **WHEN** the former status region is occupied or its tool or layout is unknown
- **THEN** Reader leaves its content and settings untouched and adds no eligibility restriction on questions

### Requirement: Transient response status on a bound Reader page

The installed Qt Reader SHALL offer a temporary Working… label beside the heading after displaying the interpreted handwritten question on the verified conversation page, while composing an answer. The feedback SHALL NOT change document text, focus, saved turns, undo history, source ink or provider requests.

#### Scenario: Reader composes a reply

- **WHEN** the question is displayed and the selected editor has room beside its heading
- **THEN** the user can see Working… until the answer is ready or the display owner changes
- **AND** the saved conversation contains only actual conversation content

#### Scenario: The user leaves or the request ends

- **WHEN** the selected page changes, the field is edited, the client disconnects or the request ends
- **THEN** the temporary label is retired without changing the page or following the user elsewhere

#### Scenario: Progress display is unavailable

- **WHEN** the renderer refuses progress, never acknowledges it or the optional display session is lost
- **THEN** Reader continues the existing guarded answer or failure path without waiting for a display acknowledgement or retrying the feedback

### Requirement: Keep Submit available during typed reply progress

On the installed editor route with the shortcut enabled, Buddy SHALL offer temporary heading feedback when it arms the next Submit after showing a typed question during Reader generation. It SHALL use the same draft subscription without another request, timer, document edit or status acknowledgement.

#### Scenario: Waiting for an answer on the conversation page

- **WHEN** the displayed typed question has a current draft binding and there is room beside the heading
- **THEN** the editor offers Working… while remaining available for another explicit Submit
- **AND** an idle draft subscription shows no pending label

#### Scenario: Editing or finishing a turn

- **WHEN** the user edits the field, submits the next question, leaves the page or the request finishes
- **THEN** temporary feedback retires without becoming part of the draft or exchange
- **AND** inability to display the label alone does not interrupt the listener, provider or reply
