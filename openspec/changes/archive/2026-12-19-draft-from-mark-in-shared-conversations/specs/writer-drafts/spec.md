## ADDED Requirements

### Requirement: Draft from an earlier selection in the shared editor

When a typed request in a shared conversation explicitly asks for a new note limited to an earlier mark, Buddy SHALL use only the exact interpreted selection revision inherited at Submit on the original bound source. Refining an existing draft SHALL keep that draft's original selection even after a later change of target.

#### Scenario: Draft from an existing circle

- **WHEN** a user asks for a note about just the earlier circle and Writer is enabled
- **THEN** Writer SHALL recognize the masked original, retain the selected source on the draft and preserve the typed question exactly once in the same conversation
- **AND** the draft SHALL identify the subject and remain available for refinement without automatic export

#### Scenario: An unavailable selection cannot broaden the request

- **WHEN** the selection is missing, uncertain or belongs to a different page
- **THEN** Buddy SHALL explain that a selection is needed without drafting from the whole page or transcript
- **AND** a replaced submission or changed source SHALL NOT authorize a stale reply
