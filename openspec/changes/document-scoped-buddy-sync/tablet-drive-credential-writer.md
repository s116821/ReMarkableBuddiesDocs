# Conditional tablet Drive credential writer

This document describes the credential writer and its maintenance protocol. In [ordinary setup](manager-tablet-drive-authorization.md), Manager forwards a one-use browser callback to the connected tablet. Buddy exchanges it for a grant and publishes the result locally. The protected writer can also remove an explicitly selected grant. Backup provisioning and synchronization use their existing operations.

## One fixed command and one existing owner

Add the Linux-only selector `--sync-mode-operation drive-credential
--sync-mode-input -` to the existing mode-maintenance entry. All three request
actions use bounded stdin. Preserve the existing argument conflicts and
reject a missing `-`, redirected input paths, alternate selectors, trailing
JSON, duplicate keys, unknown fields and unsupported versions. The maintenance transport invokes only that fixed command under the declared tablet configuration. The wired product entry sets
`REMARKABLE_BUDDIES_CONFIG=/home/root/.config/remarkable-buddies/config.json`.
Buddy requires that declared configuration to exist. Use the saved validated
`Config.paths.credentials.join("drive.json")` as the only writable leaf. The
default leaf is `/home/root/.config/remarkable-buddies/credentials/drive.json`.
The request has no config path, destination, credential name, executable path,
environment override, or provider permit.

Reuse `Store::open_existing_for_mode`, the credential-root owner marker and
the Store's `store.lock` lifetime. Require the existing ordinary isolated
family and `config.sync.enabled == false`, with no selected Reader or memory
configuration. Refuse unsupported or incomplete storage and a missing config,
Store, or credential root. The writer never initializes them. Require the
current persisted mode snapshot and token inside custody and hold the
appropriate ordinary or explicit mode lease through response delivery. Also
hold the Store inner mutation boundary through final compare, publication,
directory sync, and disk readback. Mode validation in that section must use
the existing locked load/snapshot logic rather than recursively taking the
mutex via `sync_mode_snapshot()`. Recheck the saved config and root identities
before publication. Read-only inspection and reconciliation take custody too
and perform no writes or recovery publication.

The existing runtime and sync Workers retain the same Store lock through
their live ownership. Maintenance returns `busy` while that owner exists.
An explicit maintenance operation can use the existing Manager lifecycle to quiesce the exact owner and verify release of the lock. Ordinary connected status reads Buddy’s running service.
If such a lifecycle is unavailable, report busy. Do not add an automatic
Stop/Start, force release, or a credential-specific publisher lock. The legacy
GoogleDrive refresh path can rewrite `drive.json`. An isolated qualified
transport pins the exact on-disk revision and keeps the bearer and expiry in
memory. If Google replaces the refresh token, the transport verifies the
account with the returned bearer. The current isolated Store owner asks the
protected writer to replace just that token. The writer compares the original
file, config and mode, preserves the private permissions, and reads the
replacement back before the transport adopts its revision. An intervening
disconnect or replacement takes precedence even when the account is the same.
Provider traffic occurs outside the Store mutation lock. Installed restart
and provider qualification remain part of the unattended backup acceptance.

## Private request and result

The version-1 request is a closed, action-tagged JSON object. The mode token
is the existing `{actor, sha256}` shape. An original observation binds the
config SHA-256, credential path fingerprint, private parent identity
fingerprint, current Store actor, device and epoch, and exact mode token.
The apply and readback requests carry the exact `original` object returned
by inspect, with fields `config_sha256`, `credential_path_sha256`,
`parent_identity_sha256`, `device`, `epoch`, `mode`,
`mode_token`, and `slot`. The mode uses the existing tagged mode
shape. The actor is carried in the mode token and must agree with both Store
and credential-root ownership. Slot state is either `{"kind":"absent"}` or
`{"kind":"present","sha256":"…","metadata_sha256":"…","binding_sha256":"…","collection":"…"}`.
The revision is SHA-256 over the exact checked file bytes. The metadata
fingerprint uses the existing model-credential fields, including file
identity, owner, permissions, link count, and length. A location fingerprint
or mode token is a compare value and grants no authority.

| Action | Required fields besides `control_version: 1` and `action` |
| --- | --- |
| `inspect` | `expected_mode` (mode token) |
| `apply` | `operation` (nonzero UUID), `original` (observation and slot state), `change` |
| `readback` | `operation`, `original`, `desired` (no secret) |

`change` is one of `{kind:"create", collection, binding_sha256, credential_b64}`,
`{kind:"replace", collection, binding_sha256, credential_b64}`, or
`{kind:"remove", collection, binding_sha256}`. The original slot state is
the expected file precondition, so create requires true absence and replace or
remove requires the exact present revision, metadata and binding. The desired
readback state is `{kind:"present",sha256,collection,binding_sha256}` for
create/replace and `{kind:"absent"}` for remove. An absent status requires an
existing, verified private parent and a missing leaf. Invalid, unowned or
unreadable bytes are never absence and cannot be overwritten by this writer.

The protected writer accepts the existing V1 credential schema. For create and replace, Buddy validates the exact encoded bytes, scope, access expiry and binding before writing them. The binding covers client ID, Drive permission ID and collection UUID. The limits are 48 KiB of decoded credential bytes, 68 KiB on stdin and 16 KiB on stdout. The tablet alone handles tokens and verifies the provider account. [Connected authorization](manager-tablet-drive-authorization.md) describes the separate callback and status messages that Manager can relay.

Return a single closed sanitized report with fields `report_version`, `action`,
`operation`, `outcome`, `current`, and `disk_readback_verified`. Report version is 1.
Action is `inspect`, `apply`, `readback`, or `null` when the input cannot be decoded.
Operation is the parsed UUID for `apply` or `readback` and `null` otherwise.
Current is the `observed` object in the same shape as `original`, or `null` when
there is no `verified` `current` result. Inspect returns `observed`. A `verified`
`apply` returns the intended new slot metadata in `current` and the `original`
`operation` UUID. The Boolean `disk_readback_verified` is true only for `observed`,
`verified`, `desired-state-observed`, and `original-state-observed`. Mode and
location custody must still match. For explicit pre-dispatch failures
use fixed codes for `invalid-input`, `unsupported`, `busy`,
`conflict` or `unavailable`. Apply reports `verified` only with a
verified post-publication result, or `outcome-unknown` after a possibly
committed mutation with incomplete proof. Readback reports
`desired-state-observed`, `original-state-observed`, or `unresolved`
against the retained original intent. Never emit tokens, account permission IDs,
raw paths, or filesystem/provider errors. The connected relay validates the closed status schema and tablet identity before showing the result. Renderer surfaces see only status, account label, and
opaque confirmation/reference values.

## Mode and target sequencing

1. On connection, bind consent to the selected tablet and its current state. Buddy checks the configured registration and credential slot before opening consent. Recheck the tablet identity on callback. A cancelled or replaced connection requires a fresh sign-in.
2. For an initial local-only setup, Buddy prepares the collection, exchanges the code, verifies the account and stores the checked grant on the tablet. The storage mode remains local-only until the user chooses a backup mode.
3. An explicit isolated-mode choice uses the verified grant binding. Root provisioning is a separate operation against the selected mode and epoch. Buddy’s backup ID and credential collection UUID have different meanings.
4. Before removing a valid isolated grant, Buddy durably retains its collection, binding and original tablet and backup identities in the protected credential directory. The record contains no tokens, secret or account identifier and stays out of archives. Failure to verify this record leaves the grant in place. An interruption between saving the record and removing the grant leaves the original grant in place.
5. Connected Begin uses the tablet record when the isolated slot is absent. It checks the saved backup and registration, then Finish rechecks the original evidence and verifies the account before publishing the new grant under the same binding. A profile from an earlier removal without matching evidence reports `recovery-required` before opening consent. Manager uses the same Begin request and does not supply the collection.

## Publish and reconcile the original

Use the existing Linux model-credential staged publication pattern. Extract or
reuse its private stage/seal and Linux checked-leaf primitives rather than
calling its model-name/config mutation path or duplicating the engine.
Require a real private owned parent, safe non-symlink ancestors and a single-link
owned private regular leaf. Bind the parent and exact file metadata/bytes
between observation and the last prepublication check. Prepare one exclusive
0600 private sibling, write and sync it, recheck its identity, then publish
via no-overwrite hard-link publication for create (or an equivalent existing
no-clobber primitive), atomic rename for replacement, or exact unlink for
removal. Never truncate in place and never use the unconditional atomic JSON
replacement path for absence-only create. Clean up only the still-owned
temporary and fsync the directory. Read back the actual leaf under the same
custody and compare intended bytes, new private metadata and binding (or
absence for removal). Failures before the destination syscall leave the original slot intact.
An incomplete publication acknowledgment, parent sync or readback after
possible commit is uncertain. The final compare is a concurrency guarantee for the
shared Store owner. It does not defend against an arbitrary local privileged
writer acting outside that owner.

Before possible dispatch, the protected Manager host retains one original
operation reference with its device proof, original observation, selector,
operation UUID, and intended digest/absence, following the existing protected
model-credential readback pattern. Retain only metadata and bounded target
identity for uncertainty, never the grant bytes. Keep dispatch one-use.
Persist enough original metadata in the existing protected Manager storage
using its bounded atomic record pattern to survive restart if the connected
workflow presents restart reconciliation. Keep the same target and slot blocked from another mutation while the
original outcome is unknown. No new tablet
credential ledger is required for this conditional leaf write. There is no
result replay capability in Buddy's writer.

For lost acknowledgment, timeout, partial/trailing frame or connection loss
after possible dispatch, run only `readback` on the original physical target
with the original intent and same boot/actor/device/mode/config/parent proofs.
If confirmation no longer matches, report unresolved rather than rebase. A
verified desired state resolves the current file result. Without the original
receipted commit it does not prove execution causality. Exact original state
is also a current observation, not permission to send the old grant again.
Changed bytes, missing custody or insufficient proof remain unresolved. A new
explicit operation can only follow resolution of the old target outcome, a
fresh inspection, and where needed fresh private consent. Never mint
success from a previous response, teardown, a working SSH session, or a failed
command's exit alone.

## Code and verification plan

- Buddy `src/main.rs` and `src/mode_maintenance.rs` dispatch the fixed
  selector. A scoped `src/mode_maintenance/drive_credential.rs` owns the closed
  wire types, admission and sanitized report. Extend the existing Store
  maintenance and mode helpers in `src/storage/maintenance.rs`,
  `src/storage/recovery.rs` and `src/storage/sync/mode.rs` only where the
  existing private lock and snapshot interfaces need shared access. Give
  local V1 validation and credential-file operations a narrow seam under
  `src/storage/drive.rs` or `src/storage/drive/credential_file.rs`. Reuse
  `src/config/model_credential/linux.rs` and `src/storage/files.rs` for
  checked publication primitives. The isolated provider path in
  `src/storage/sync/isolated/provision.rs` keeps its installed gate and separate
  publisher ownership.
- Both Manager editions use the connected tablet’s consent and status operations. They open the browser, relay its one-use callback and display Buddy’s reported state. The tablet owns the grant and provider exchanges. [Connected Drive setup](manager-tablet-drive-authorization.md)
- Rust fixtures exercise absent create, competing create, same-binding
  replace/remove and stale bytes/metadata including a change just before
  publication. Cover malformed or oversize V1, incompatible binding, changed
  mode/epoch/config/actor/parent, symlink/hardlink or unsafe permissions,
  already-held Store by a runtime-style owner, and durable visibility/readback
  on failure before and after publication, parent sync and output loss.
  Assert zero state changes for inspect/readback/error paths and no credentials
  in any result. Take the actual fixed CLI path in subprocess fixtures.
- Exercise both hosts with a matching callback, wrong state, connection loss and a lost finish acknowledgment. Verify that disconnect clears live provider status. Confirm actual provider visibility and account isolation on the participating tablets. An unattended backup also requires proof that a real tablet can refresh its grant and finish a backup after Manager exits.

## Pinned source basis

- Buddy `c1dd74b23a1b9877aa46fccdde33a804b91ad28e`.
  [Mode dispatch and output custody](https://github.com/s116821/ReMarkableBuddies/blob/c1dd74b23a1b9877aa46fccdde33a804b91ad28e/src/mode_maintenance.rs#L284),
  [Store exclusivity and root ownership](https://github.com/s116821/ReMarkableBuddies/blob/c1dd74b23a1b9877aa46fccdde33a804b91ad28e/src/storage/maintenance.rs#L100),
  [Linux credential publication](https://github.com/s116821/ReMarkableBuddies/blob/c1dd74b23a1b9877aa46fccdde33a804b91ad28e/src/config/model_credential/linux.rs#L587),
  [Drive V1 binding](https://github.com/s116821/ReMarkableBuddies/blob/c1dd74b23a1b9877aa46fccdde33a804b91ad28e/src/storage/drive.rs#L28),
  [runtime refresh](https://github.com/s116821/ReMarkableBuddies/blob/c1dd74b23a1b9877aa46fccdde33a804b91ad28e/src/storage/drive.rs#L391),
  [mode ledger](https://github.com/s116821/ReMarkableBuddies/blob/c1dd74b23a1b9877aa46fccdde33a804b91ad28e/src/storage/sync/mode.rs#L601),
  and [closed installed provisioner](https://github.com/s116821/ReMarkableBuddies/blob/c1dd74b23a1b9877aa46fccdde33a804b91ad28e/src/storage/sync/isolated/provision.rs#L205).
- Manager `49eddc07cd3ce9c0dc4f38bb45682515b6e3a1bf`.
  [Fixed credential transport](https://github.com/s116821/ReMarkableBuddiesManager/blob/49eddc07cd3ce9c0dc4f38bb45682515b6e3a1bf/host/model_credential_transport.py#L156)
  and [original-operation readback](https://github.com/s116821/ReMarkableBuddiesManager/blob/49eddc07cd3ce9c0dc4f38bb45682515b6e3a1bf/host/model-credential.mjs#L100).
