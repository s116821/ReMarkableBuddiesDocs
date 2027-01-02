# Preserve the reported format

Buddy's [notebook exporter](https://github.com/s116821/ReMarkableBuddies/blob/e273a9cd13fb186edf4069ee174614daffa578e5/src/storage/notebook_backup.rs)
returns the archive's format in the existing version 1 report. A notebook with
source targets uses format 6. Both formats report the same counts, media
completeness and presence of configuration. Neither carries selected scopes
or receipts in this operation.

Use one allowlist in Manager's existing summary parser for both transport
and display. Preserve the reported number in the typed result. Keep the
operation, exit, connection and media checks intact. An archive check
cannot authorize a restore, infer the state of a running service or repeat
a previous export.
