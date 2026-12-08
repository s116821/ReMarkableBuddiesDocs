## 1. Implementation and validation

- [x] Read a bounded local package record in ordinary wired observation.
- [x] Validate optional package metadata and show the recorded version and firmware mismatch in the shared Installed Buddy row.
- [x] Exercise known and missing or ambiguous package records and the existing observation and installation boundaries.

## Verification

The modeled SSH case reads the package record with a missing service and verifies that only fixed observation commands and read-only SFTP are used. The observation contract accepts prior results, rejects invented provenance, and limits the new fields. The browser helper exercise checks the recorded version, firmware mismatch, conflicting firmware, missing record, and disabled installation.

Physical USB confirmation on the authorized Windows host is a delivery check for the review candidate.
