# Google Drive authorization for a connected tablet

Both Manager editions can start setup for the selected, connected tablet. Buddy supplies the consent request using the project's registered Google client. The user chooses their own Google account in the system browser. Manager returns the one-use callback to the same tablet.

Buddy exchanges the code, verifies the account and application-data scope, and stores and renews the grant. Browser and Electron can manage the same tablet without keeping Google credentials. Disconnecting clears the current Manager status. If setup is interrupted, reconnect and inspect the original operation.

The tablet can report a saved connection, a fresh Google verification, and the time and outcome of its last verified backup. Restoring a verified archive is a separate explicit operation.

See the [backup requirements](specs/document-scoped-buddy-sync/spec.md) and [tablet credential writer](tablet-drive-credential-writer.md). The [former two-grant design](https://github.com/s116821/ReMarkableBuddiesDocs/blob/a841938d370a3e64d2aba8344f5be2bd02496141/openspec/changes/document-scoped-buddy-sync/manager-tablet-drive-authorization.md) records the previous implementation and its fixture results.
