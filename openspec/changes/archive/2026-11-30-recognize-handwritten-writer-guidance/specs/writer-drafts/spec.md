## ADDED Requirements

### Requirement: Handwritten drafting instructions have an explicit mark

When Writer receives a handwritten note request, it SHALL recognize a hand-drawn triangle inscribed in a circle with all three vertices meeting the circle as a guidance mark when a drafting instruction is clearly associated with it on the request page. Writer SHALL use those words as explicit guidance for that note and keep them separate from the source text it is asked to turn into prose. The request SHALL retain its original submission, source scope and export behavior.

#### Scenario: A marked instruction accompanies an equation

- **WHEN** the person asks Writer for a note from a page or circled passage and writes “keep the equations, omit my scratch work” beside the triangle inscribed in a circle
- **THEN** Writer receives that instruction when drafting, retains the equations as source and does not copy the instruction into the note as source text.

#### Scenario: Similar shapes occur in ordinary material

- **WHEN** a page contains a delta, a gradient symbol, a circled equation or a diagram with no clearly associated drafting instruction
- **THEN** Writer treats that material as source and continues the requested note without inferring an instruction.

#### Scenario: A note draws on the whole notebook

- **WHEN** the person requests a whole-notebook note and supplies marked guidance on the request page
- **THEN** Writer uses that guidance with the requested notebook scope, and writing on other source pages remains evidence for the note.
