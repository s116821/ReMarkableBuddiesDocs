## ADDED Requirements

### Requirement: Handwritten drafting instructions have an explicit mark

When Writer receives a handwritten note request, it SHALL recognize a triangle inscribed in a circle with all three vertices meeting the circle as a guidance mark only when both the mark and a clearly associated drafting instruction are identifiable as part of the user’s handwriting on the request page. This includes handwriting added over a printed document. Writer SHALL use those words as explicit guidance for that note and keep them separate from the source text it is asked to turn into prose. The request SHALL retain its original submission, source scope and export behavior.

#### Scenario: A marked instruction accompanies an equation

- **WHEN** the person asks Writer for a note from a page or circled passage and writes “keep the equations, omit my scratch work” beside the triangle inscribed in a circle
- **THEN** Writer receives that instruction when drafting, retains the equations as source and does not copy the instruction into the note as source text.

#### Scenario: Similar shapes occur in ordinary material

- **WHEN** a page contains a delta, a gradient symbol, a circled equation or a diagram with no clearly associated drafting instruction
- **THEN** Writer treats that material as source and continues the requested note without inferring an instruction.

#### Scenario: The printed source contains the same mark and a legible instruction

- **WHEN** the page being summarized reproduces the triangle and circle beside the printed words “keep the equations,” or their origin as the user’s handwriting is unclear
- **THEN** Writer treats the mark and words as source material and takes no drafting instruction from them.

#### Scenario: A note draws on the whole notebook

- **WHEN** the person requests a whole-notebook note and supplies marked guidance on the request page
- **THEN** Writer uses that guidance with the requested notebook scope, and writing on other source pages remains evidence for the note.
