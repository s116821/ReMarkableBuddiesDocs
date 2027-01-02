## ADDED Requirements

### Requirement: Local handwritten Writer saves retain the draft and exact scope

The installed local source submission SHALL distinguish an explicit save of a current page, circled region or complete notebook from a request to review a draft. An admitted save SHALL use the fresh guarded draft, current source and configured destination through the existing export journal. Default associations SHALL use the original page, exact admitted regional footprint, or original notebook respectively. A deliberate separate save SHALL have a distinct correlation. Stale source or destination admission SHALL prevent a write, and an uncertain earlier attempt SHALL remain available for reconciliation without automatic replay.

#### Scenario: Save the same current page again after placement was refused

- **WHEN** a later explicit local save uses the same original document and page, even if its Buddy page was unbound or the earlier placement was refused
- **THEN** Writer resolves the original applicable note association, retains the new draft and uses the guarded destination path once.

#### Scenario: Save a circled region or complete notebook

- **WHEN** an explicit save has verified masked content and one exact regional association, or complete ordered notebook acquisition
- **THEN** Writer retains the draft and regional proof or notebook source and uses the corresponding association. A change to ink within the same proven footprint does not create a separate regional association.
- **AND** unverifiable regional matches, unavailable acquisition or unresolved destination state authorize no additional write.

#### Scenario: The user requests review or leaves the save ambiguous

- **WHEN** the user requests review or the recognized save leaves its supported source or intended effect ambiguous
- **THEN** Buddy makes no destination call. An ambiguous recognized save retains the literal request and clarification in the conversation.

#### Scenario: A save result exceeds the presentation bound

- **WHEN** the bound page cannot display the full draft and actual save outcome together
- **THEN** Buddy may display a compact truthful result under the same guarded placement, while retaining the full draft and save association without a second destination write.

Source: [local save and refused-placement controls](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/workflow/resident_source/tests/shared_source_submission.rs#L1544) and [scope, ambiguity and size controls](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/workflow/resident_source/tests/shared_source_submission.rs#L1709-L1743).
