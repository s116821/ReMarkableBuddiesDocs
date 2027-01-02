## MODIFIED Requirements

### Requirement: Explicit complete notebook archive controls
Both companions SHALL expose deliberate inspection and policy-previewed once-only export through the existing explicit notebook selectors. They SHALL accept only complete-media summaries for notebook formats 4 and 6, preserve the reported format and configuration-presence flag, and require zero selected scopes and selection receipts. Legacy archive behavior SHALL remain unchanged.

#### Scenario: Complete archive observed
- **WHEN** a matching bounded report is received with successful exit and current wired identity
- **THEN** the companion reports complete archive closure without runtime, native, restore or off-device durability claims.

#### Scenario: Notebook with source targets
- **WHEN** a confirmed export or a deliberate folder check returns a valid format 6 report
- **THEN** Manager preserves format 6 and shows the result for the requested operation
- **AND** checking a previous export leaves its original outcome unchanged

#### Scenario: Unsupported or failed output
- **WHEN** a frame is malformed, unsupported, incomplete or followed by a nonzero exit
- **THEN** it grants no success or fallback; a possibly dispatched export remains unknown unless an exact producer refusal establishes no export writes began.
