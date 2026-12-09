## Decisions
The existing conversation store resolves (notebook ID, page ID). Reuse requires a matching live page and the appropriate conversation. Do not allocate a second registry. An imported binding must be requalified on the actual device before reuse. A missing, imported-only, conflicting or stale binding cannot authorize writes to an occupied page. Continue to validate the original source and placement before writing to a new page.

The standalone prepared-page route can start on a verified blank successor. It has no authoritative binding lookup for an occupied successor, so it leaves that page alone. A heading serves only as display text.

## Scope
Remove reads, writes, screenshot captures and the wait dedicated to building a heading cache. Preserve capture for handwriting, actual page navigation, and checks protecting user content. Existing on-disk image files can be ignored without scanning notebooks or modifying backup formats.
