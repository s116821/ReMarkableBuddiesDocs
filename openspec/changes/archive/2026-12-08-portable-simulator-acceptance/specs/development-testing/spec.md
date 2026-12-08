## MODIFIED Requirements

### Requirement: Discoverable portable development workflow

The repository SHALL link the simulator testing checklist from AGENTS.md and the simulator documentation. Contributors SHALL be able to run the checklist using repository files and ordinary CLI tools. The specification, supplied task or linked public GitHub issue or pull request SHALL provide the acceptance criteria.

See `.agents/skills/reader-simulator-testing/SKILL.md` and `openspec/README.md`.

#### Scenario: Contributor without a development tablet

- **WHEN** a contributor has the repository and the task but no development tablet
- **THEN** they can run the documented offline scenarios, submit the results and identify which checks still require hardware.

#### Scenario: Optional agent tool unavailable

- **WHEN** a checklist refers to an agent tool the contributor cannot use
- **THEN** the documented manual steps let them complete the same work and report the results.
