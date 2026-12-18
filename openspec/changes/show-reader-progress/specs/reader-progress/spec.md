## ADDED Requirements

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

- **WHEN** the renderer refuses progress or the optional display session is lost
- **THEN** Reader continues the existing guarded answer or failure path without retrying the feedback
