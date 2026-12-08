## Decisions

The replacement tablet uses its own protected grant on the same installed Google application and account. Buddy checks the unexpired bearer and active Drive account before reading the app's private namespace. The connected observer never refreshes a grant. If renewal is necessary, the normal tablet connection flow owns it.

A historical Drive root records the backup and device labels, provider root identity and an opaque original grant digest. That digest includes the prior collection, so it cannot be compared with the replacement's independent collection. The matching private app-data namespace and exact observed root and child identities establish what can be read. They do not authenticate the old physical device or associate its label with a notebook actor.

The original marker references the exact immutable data manifest. The existing format-6 validator supplies its actor and generation from the checked bytes. Recovery accepts a distinct actor with complete declared media. The receiving package oracle still verifies the full closure and the existing replacement Prepare still admits only an empty initialized destination. Historical formats that lack that provenance cannot use this replacement route.

## Wired request and reply

The existing `read-isolated-backup` and `download-isolated-backup` selectors keep their stdin and version-1 outer framing. Each request carries the original invocation UUID in `operation`, the destination's inspected `expected_mode: {actor, sha256}`, and the remaining `budget_ms` in the existing range of 1–60,000.

| Action | Recovery input | Successful nested reply |
| --- | --- | --- |
| `discover` | `recovery: {}` and an optional top-level `cursor` | `recovery-sources` with `sources: [{reference, device, backup}]` and `next_cursor` |
| `list` | `recovery: {source_reference}` and an optional top-level `cursor` | `recovery-listed` with `source`, `revisions: [{reference, marker_sha256}]` and `next_cursor` |
| `select` | `recovery: {source_reference}` and an exact top-level `revision` | `recovery-selected` with `source`, `revision`, `origin: {actor, generation}`, `marker_b64`, `data_backup` and `portable_configuration` |
| `download` | `recovery: {source_reference}`, exact `revision` and exact `marker_sha256` | A streaming header followed by the existing verified member framing |

Source and revision references are opaque SHA-256 strings scoped to the connected recovery mode, saved configuration, grant binding, and observed source. Each reply page contains up to 64 entries. The Manager keeps the original source and marker digest in private invocation custody. A malformed or stale selection is unavailable.

A replacement download's original header includes `request_operation`, `device`, `backup`, `source_reference`, `origin`, `revision`, `inventory_sha256`, `object_count` and `payload_bytes` alongside the existing `report_version`, selector and streaming status. It omits the isolated mode epoch, which the historical root does not record. The ordinary source-tablet reply retains its epoch and previous shape. Read-only provider IDs, grant fingerprints and access tokens stay on the tablet.

Manager verifies the complete frame and successful process exit, stages the exact bytes, and uses the existing package oracle, source confirmation, and version-3 replacement lifecycle from the notebook archive flow. Portable settings keep their independent path. Any interrupted or failed stream preserves the existing cleanup and unknown-outcome rules.

## Qualification

The current independent provider application qualification gate applies to both catalogue routes. Synthetic two-store tests can exercise the ordinary command encoders, the connected stage/restore operators and the fixture provider. The installed Manager integration and live Google/physical replacement qualification remain tracked in the enclosing backup workflow.
