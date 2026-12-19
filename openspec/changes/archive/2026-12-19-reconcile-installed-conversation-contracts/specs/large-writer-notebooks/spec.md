## ADDED Requirements

### Requirement: Installed whole-notebook Writer admits complete saved originals

An explicit installed whole-notebook note SHALL retain the exact request and require complete source coverage in native order. Admission SHALL bind the notebook, original page identities, scene bytes, layout and template inputs to an independently checked saved-source revision, and bind the exact ordered rendered images to that revision. Only verified Buddy-owned pages may be excluded. An original with no available scene SHALL be treated as blank only when independently admitted as blank. Writer SHALL preserve blank positions, keep visual observations separate from transcribed writing, and require current live page and order as well as current saved originals.

#### Scenario: A complete supported notebook exceeds one recognition batch

- **WHEN** the admitted ordered source fits the aggregate limits but requires more than one recognition request
- **THEN** bounded batches preserve every original position and feed one complete notebook plan. A later unreadable original, failed batch or exceeded budget prevents a partial draft.
- **AND** any enabled confirmed handwriting examples are selected once for the complete notebook, exclude every target image, and contribute no note content. The source records the correction revisions used.

#### Scenario: A saved original is unsupported or no longer current

- **WHEN** another original changes, an image differs from its sealed source, a required scene or paper layout cannot be rendered completely, or only the open window is available
- **THEN** Buddy refuses at the applicable admission or publication boundary without substituting a page-only draft.

#### Scenario: A supported original uses stock ink or patterned paper

- **WHEN** the admitted profile can fully render the page
- **THEN** rendering preserves visible stroke extent, order and dots. For a pinned patterned template it retains the template identity and renders the ink on a plain, legible recognition image without printed artwork.

Source: [saved original admission](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/workflow/resident_source/original_pdf/saved_notebook.rs#L408-L579) and [stock Writer batch and refusal fixture](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/workflow/orchestrator/stock_reader/writer/notebook/tests.rs#L85).
