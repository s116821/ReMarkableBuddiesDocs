## ADDED Requirements

### Requirement: Display ordinary source-target notebook accounting
Both Manager hosts SHALL accept generation 6 alongside generations 1 through 4 in current and retained v3 inspection fields. They SHALL preserve the reported format and exact counters, allow notebook subtotals with format 4 or 6, and enforce all other v3 field, status and privacy rules.

#### Scenario: Current notebook with a saved source
- **WHEN** the verified tablet returns a valid v3 report for an ordinary generation 6 notebook
- **THEN** both hosts preserve format 6 and its nonadditive notebook totals in the existing view

#### Scenario: Malformed or unknown version
- **WHEN** a report claims format 5, another unknown generation, a noncanonical number or an inconsistent notebook total
- **THEN** neither host displays a complete report or retries with a different command
