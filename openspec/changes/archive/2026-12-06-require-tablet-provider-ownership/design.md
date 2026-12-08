# Design

Remove the detached browser helper route, Electron IPC/preload actions and shared Angular controller. Stop packaging the OAuth client and host grant tools. The Google Drive view asks the operator to reconnect when no tablet is observed. A connected tablet without an eligible Drive reporting operation gets a status-unavailable message. A saved storage mode alone is insufficient to show provider connectivity.

An upgrade treats abandoned Manager grants as inert. It does not open, import, delete or revoke them. Tablet credentials, cloud backups and local archive operations are outside this change.

The shared backup draft currently uses the Manager grant for Google requests, including the read used to browse or download backups. Its tablet setup also relies on a Google token exchange in Manager. Those paths require tablet-owned consent/exchange, status and backup inspection/streaming capabilities before they can ship. Existing local export/restore, mode receipts and the isolated archive format can be reused. The Capacities preview already delegates exchange and grant reports to Buddy. Its Manager-side discovery fetch must use registration and authorization information supplied by the connected tablet instead of fetching provider metadata from Manager. Preserve its original-operation reconciliation and grant-state checks.

Connected releases may use their existing narrow host transport for a verified, fixed operation. The browser may open consent and relay the result for that operation. No detached account, host credential import, provider token transport into Manager, or new Buddy service API is part of this change.
