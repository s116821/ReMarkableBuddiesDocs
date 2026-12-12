# Checking an isolated backup from Manager

Connect and select the tablet to see the backup state that Buddy can report, including the time of its last verified backup. When the tablet disconnects, Manager clears the current status and offers reconnect guidance. An unavailable tablet gives no evidence that the backup is empty.

If the connected tablet supports selecting a cloud revision for restore, the tablet reads Drive and identifies the original marker and its verified ancestry. Manager can stage and validate the returned bytes using the [existing package verifier and restore flow](manager-isolated-backup-download.md). A previously exported local archive remains a file the user can inspect.

For recovery after losing the source tablet, see [the replacement notebook recovery contract](../../specs/notebook-restore-companion/spec.md#recover-an-original-drive-notebook-backup-on-a-replacement-tablet). The replacement tablet can use its own admitted Drive grant to find the original revision.

The [previous disconnected prototype](https://github.com/s116821/ReMarkableBuddiesDocs/blob/a841938d370a3e64d2aba8344f5be2bd02496141/openspec/changes/document-scoped-buddy-sync/manager-isolated-backup-reader.md) documents the historical fixtures and validation rules. Its desktop login and provider transport have been retired.
