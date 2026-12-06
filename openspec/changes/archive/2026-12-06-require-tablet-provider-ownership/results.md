# Verification and remaining preview dependencies

The retirement is implemented in [Manager PR 109](https://github.com/s116821/ReMarkableBuddiesManager/pull/109)
at `6b926f83320a6aa234d6c22414af4a1d75c5ee8b`. Merge the Manager correction
before publishing the specification.

The shared Manager UI renders reconnect guidance before observation and after
disconnect. A connected tablet without a supported Drive status operation
reports status unavailable. The authenticated loopback helper refuses all
former detached Drive actions and Electron exposes no detached auth bridge.
The browser and Electron fixtures verify a pre-existing synthetic grant is
unchanged. The ordinary local archive view still works. Linux source and packaged
Electron passed with the paired browser helper. No live provider or
tablet qualification was performed for this retirement.

## Shared backup preview

[Manager PR 76](https://github.com/s116821/ReMarkableBuddiesManager/pull/76)
at `3f424f971d244063fa42a78a8c618a55a6493785` still has the detached grant
and a separate tablet setup that redeems Google consent in Manager and passes
credential bytes to the tablet. Its cloud browser and downloader consume the
Manager grant through the qualified host Drive client. That topology cannot
ship. Read-only tablet slot inspection, original-operation readback, conditional
local mode selection and provisioning, and staged archive verification are
separately reusable. A slot receipt is evidence about durable configuration,
not a provider health or account report.

The combined [Buddy preview](https://github.com/s116821/ReMarkableBuddies/pull/139)
at `d2828bc1c9ca756e5a8ef9b497276e10a2474d59` has protected
`--sync-mode-operation drive-credential` inspection and conditional slot writes,
including original readback. It has no tablet-owned Google consent exchange
or provider-status handler at that revision.

Before enabling connected Drive, Buddy needs a bounded consent operation that
exchanges and verifies the Google grant on the tablet, and a sanitized status
operation for the selected tablet's grant and backup state. Cloud browsing and
download additionally require tablet-owned listing and archive retrieval, either
staged on the tablet or passed over the verified wired transport without
provider credentials. Preserve archive integrity, device settings and
original-operation reconciliation. Existing peer merge, package and installed
qualification gates still apply.

## Capacities preview

[Manager PR 81](https://github.com/s116821/ReMarkableBuddiesManager/pull/81)
at `46d7103599296a3bd09b71d2ff7d08a651aff1fc` includes the same Google preview.
It already sends only bounded consent proof to Buddy for Capacities exchange.
Its current grant inspection, original receipt and disconnect paths use the
selected tablet. Its consent broker still fetches the provider discovery
document on the host. Before enabling consent, the verified tablet must supply
the registration and checked authorization parameters, including issuer,
callback binding and permitted scopes, so Manager can open consent and relay
the original response without direct provider metadata requests. The required
REST client registration and physical provider qualification remain pending.
