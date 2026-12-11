# Manager foundation

The [Manager repository](https://github.com/s116821/RemarkableBuddiesManager)
contains one Angular application delivered as a static browser app and an
Electron desktop app. This is a **foundation preview**, not a completed tablet
installer or updater. In the desktop app or local browser helper, select
**Read tablet state** to check a tablet over USB. A standalone web deployment
shows the connection setup guide. [Wired observation on Linux and Windows](manager-wired-observation.md)

The shared renderer now organizes its supported capabilities by
[user workflow](manager-workflows.md). The original foundation scope below remains
historical qualification context, not a requirement to display preview marketing
or every implementation editor on the landing page.

## Public setup and checks

On Ubuntu 24.04 x64, download `manager-linux-x64.deb` from the official Manager
release. Compare `sha256sum manager-linux-x64.deb` with the SHA-256 shown for
that asset. Run `sudo apt install ./manager-linux-x64.deb` from its directory.
This installs Chromium's sandbox helper with the permissions it needs. Open
**ReMarkableBuddies Manager** from Applications.

For USB access, configure the protected profile and Python environment in the
[Linux wired setup](https://github.com/s116821/ReMarkableBuddiesManager/blob/main/docs/wired-observation.md#linux-host-setup).
The installed package includes its Python requirements at
`/usr/lib/remarkable-buddies-manager/resources/host/requirements.txt`.
Run `/usr/bin/remarkable-buddies-manager` from the terminal where you exported the two variables.

To use USB from Applications too, copy
`/usr/share/applications/remarkable-buddies-manager.desktop` to
`~/.local/share/applications/` under the same name. Replace the copy's `Exec`
line with this one, substituting the absolute paths to your profile and interpreter.

```ini
Exec=/usr/bin/env "MANAGER_WIRED_CONFIG=/absolute/path/to/config.json" "MANAGER_WIRED_PYTHON=/absolute/path/to/bin/python" /usr/bin/remarkable-buddies-manager %U
```

Remove the per-user launcher when you uninstall Manager.

Clone Manager normally or use the ecosystem's selective bootstrap. Use Node
24.21.0, npm and Git. Then run `npm ci` and `npm start` for the browser;
`npm run desktop` builds and opens Electron. No private tools, account or tablet
are required. GitHub forks can run the same read-only PR checks; official release
publication is restricted to the upstream repository.

Run `npx playwright install --with-deps chromium`, `npm run check`,
`npm run package`, then `npm run test:package`. Headless Linux requires
`xvfb-run -a npm run check` and `xvfb-run -a npm run test:package`.
`check` includes ESLint, version tests, Angular production build, responsive
browser checks and actual sandboxed Electron renderer checks. Optional desktop
screenshots use `MANAGER_CAPTURE=1`; required checks assert actual rendered content,
runtime identity and isolation independently of headless screenshot support. Package verification
launches the packaged desktop executable. Windows x64 and Linux x64 are the
foundation's portable desktop targets. macOS, signing/notarization and desktop
automatic updates remain later delivery; do not infer their support.

Release fixtures additionally require Python 3.12. Install the hash-locked
maintained tools with `python -m pip install --require-hashes -r cicd/release/python-tools.lock`,
then run `npm run test:release`. These fixtures use real local Git repositories
and Python Semantic Release to verify project workflow and release-identity rules.
No experimental production tags or tablet operations are required.

## Architecture and scope

Angular 22.2.0 and TypeScript 6.0.3 compile shared components. Electron 44.4.5
loads the same static output with a sandboxed, context-isolated renderer and no
Node integration. The preload exposes host identity and the separately specified bounded
[wired observation/cancel capability](manager-wired-observation.md); arbitrary
command IPC remains unavailable. The main process denies unapproved navigation, popups and permissions.
The sole external link opens the public Docs hub in the system browser.

Browser output is `dist/manager/browser`, deployable under a static server's root
or subdirectory. No site hosting is provisioned. The bounded Linux wired observation path uses an explicit authenticated
loopback companion helper for browsers and controlled SSH/OS integration for Electron. Neither permits a queryable Rust Buddy service/API.

REM-41 still owns host transport, identity/authentication, separate Manager/Rust
release discovery, compatibility checks, install/update/rollback, page-extension
dependencies, service-state verification and preserve-data uninstall. REM-42 owns
configuration and owned-data management through both hosts. No capability here
claims these outcomes or RM2/Paper Pro validation.

## Buddy provider connections

The tablet owns its Google Drive, Capacities and model-provider connections.
Manager can help with consent for a supported connected tablet. It displays
status reported by that tablet. If the tablet is disconnected, reconnect it
over USB and select **Read tablet state**. Eligible local archive operations
are available separately under **Backup & sync**.
[Google Drive in Manager](https://github.com/s116821/ReMarkableBuddiesManager/blob/main/docs/drive-auth.md)

## Version and release contract

Manager tags/releases are independent of the
[Rust application](https://github.com/s116821/ReMarkableBuddies/releases).
No maintained source version is authoritative. Development builds display
`0.0.0-dev-<commit>[-dirty]`. The [release contract](../openspec/specs/release-versioning/spec.md)
uses pinned Python Semantic Release 10.7.0 for a read-only semantic candidate
before build, and tag-only creation after every required gate passes. Scoped feat
increments minor, recognized maintenance increments patch, and breaking changes
calculate major even at 0.x. The separate REM-35 guard blocks premature 1.0.
There are no generated version-bump commits.

Explicit documentation-only paths skip tags and all main application builds.
Unknown paths, dependencies, tests and workflow changes are application relevant;
mixed code/docs changes release normally. Application changes cannot use a docs
PR title. Required PR checks still finish for docs-only changes.

The ordered application workflow runs checks, builds frozen candidate artifacts,
then exercises those downloaded artifacts on Windows and Linux without rebuilding.
Build produces `manager-browser.zip`, `manager-win32-x64.zip`,
`manager-linux-x64.zip` plus `provenance.json`; separate retained development
browser output preserves the existing development/Tailwind checks on both hosts.
Archives contain source/version metadata and verified SHA-256 digests. The
unchanged four-field build-info schema's `official:true` identifies the controlled
recipe; an unpublished CI candidate is not a trusted release or installer.

One final release job alone creates the official annotated tag and publishes the
same integration-tested bytes. It requires an exact merged-main source proof and
successful preceding gates. Single-first-parent push admission refuses ambiguous
batches; actual main commit semantics are checked independently of the PR title.
Failed sources are not backfilled by later successes. Maintained Actions serialize
publication, observe an exact draft ID and upload only missing verified assets
without overwrite. Explicit failed-job retries reuse retained artifacts for 14
days; conflicting tags/assets refuse. Outside writers are not covered by an
atomic immutability guarantee. These portable archives are not tablet installers.

## Protected model credential file

Both companions support deliberate management of the already declared protected
credential file under the [bounded consumer specification](../openspec/specs/protected-model-credential-companion/spec.md).
Use the [Manager saved-file guide](https://github.com/s116821/ReMarkableBuddiesManager/blob/main/docs/model-credential.md)
for Install/Replace/Remove, exact private input, original-only checks and their
expiry/capacity limits. Reference editing remains a separate explicit operation;
saved file presence establishes neither provider authentication nor runtime adoption.

## Source-cache slot inventory

Both companions provide an explicit read-only snapshot of bounded source-cache slot
metadata under the [consumer specification](../openspec/specs/source-cache-inventory-companion/spec.md).
Use the [Manager inventory guide](https://github.com/s116821/ReMarkableBuddiesManager/blob/main/docs/source-cache-inventory.md)
for deliberate inspection, empty/refusal states and local Stop waiting. Contents
remain unread and unvalidated; source freshness and runtime remain unverified.
Apparent slot lengths are neither allocated nor reclaimable space and are not
added to aggregate owned-data totals. The snapshot grants no cleanup permission.
Inventory quiesces pending observation requests without global cancellation;
retained uncertain operations keep their original lifetimes.

## Conversation discovery

The reviewed implementation provides explicit read-only Buddy conversation-ID
snapshots in both companions. See the [central discovery guide](manager-conversation-discovery.md)
for the reviewed Manager manual, empty/refusal semantics, local Stop and limits.
Its [consumer requirements](../openspec/specs/conversation-discovery-companion/spec.md)
record the implemented contract and accepted Windows/Linux retained-package
qualification. Physical-device/runtime health and final paired merge/publication
remain separate outcomes. No selection or deletion action follows.

## Historical conversation management

Both companions provide explicit selection, fresh Inspect/Prepare, deliberate
once-only logical removal and original-intent read-only Status. See the
[central management guide](manager-conversation-management.md),
[consumer requirements](../openspec/specs/conversation-management-companion/spec.md)
and [completed implementation archive](../openspec/changes/archive/2026-10-28-manage-historical-conversation-companion/results.md)
for accepted source/Windows+Linux retained qualification and exact limits.
Retained history/media/export associations/native pages remain; physical
reclamation, synchronized deletion and native/runtime health are not implied.
Final paired review, normal merge and actual-main/publication stay separate.

## Restore an archive already on the tablet

Both companions provide a preview and separate confirmation to add compatible archived Buddy data while keeping current records. See the [central restore guide](manager-ordinary-restore.md), [consumer requirements](../openspec/specs/ordinary-archive-restore-companion/spec.md) and [detailed consumer contract](../openspec/changes/archive/2026-10-28-restore-ordinary-archive-companion/contract.md). Exact counts are optional technical details; media completeness and inactive saved settings are explicit. Earlier unconfirmed results remain distinct from a later check finding expected data. This does not download a backup, set up an empty/replacement tablet or restore native pages. Source/retained qualification, tablet/runtime health and final release are separate outcomes.

## Inspect and export historical archives

Both companions expose whole-archive checks and policy-previewed once-only history export. See the [central archive guide](manager-selected-archives.md) for content/exclusions, original uncertainty, exact accepted Windows/Linux qualification and remaining restore/cloud/native limits. Final merge/publication is separate.

## Central specifications and coordinated delivery

The central capability is `openspec/specs/manager-foundation`. Its complete plan
was committed under `openspec/changes/manager-foundation` before Manager code.
Keep all future specifications/workflow skills here, with pointers in Manager.
Review linked Docs and implementation PRs at exact revisions. Merge the central
migration first, verified Manager implementation next, and corresponding as-built
Docs synchronization/archive immediately after. Archive only the completed bounded
foundation; full REM-41/42 acceptance stays outstanding.

## Framework sources

- [Angular version compatibility](https://angular.dev/reference/versions)
- [Angular static deployment](https://angular.dev/tools/cli/deployment)
- [Node release schedule](https://nodejs.org/en/about/previous-releases)
- [Electron stable releases](https://releases.electronjs.org/release?channel=stable)
- [Electron process model](https://www.electronjs.org/docs/latest/tutorial/process-model)
- [Electron security](https://www.electronjs.org/docs/latest/tutorial/security)

## Shared styling conventions

The completed [shared Tailwind capability](../openspec/specs/manager-shared-tailwind/spec.md)
uses one theme and reusable accessible components across browser and Electron.
Follow the Manager [styling guide](https://github.com/s116821/RemarkableBuddiesManager/blob/main/docs/styling.md)
for literal utilities, semantic tokens and development/production host checks.
Native Linux and independent Windows evidence are separately attributed in the
[bounded verification archive](../openspec/changes/archive/2026-10-08-manager-shared-tailwind/verification.md).
Tablet transport and installer gates remain separate.

The [saved handwriting correction guide](manager-handwriting-corrections.md) covers explicit-profile inspection, fresh exact-record removal confirmation, retained history and original-operation uncertainty in both companions. Recognition effectiveness and provider/native integration remain separate.

## Deliberate storage preparation

Both companions add policy-only **Review storage setup** and separate
**Prepare storage** using the existing fixed Initialize selector. Review sends no
tablet command; confirmation permits normal configured owned-storage creation and
recovery, including owned staging cleanup. Saved mode remains unchanged. See the
[Manager setup guide](https://github.com/s116821/RemarkableBuddiesManager/blob/main/docs/storage-initialization.md)
for prerequisites, bounded history and the manual command equivalent.

A complete validated original success means storage prepared, without runtime,
cloud or durability qualification. A possibly dispatched operation without an
admitted result remains unconfirmed. Current inspection cannot settle it, and
unknown history blocks another initialization for the same connection within the
host lifetime even after reboot. History is in memory only; restart supplies no
reconciliation. Physical tablet/provider/native qualification remains separate.

## Service stop qualification

The Stop Buddy controls are under active implementation. Both production profiles
remain disabled; review reports an unqualified installation and offers no stop.
See the [current scope and remaining gates](https://github.com/s116821/ReMarkableBuddiesManager/blob/main/docs/service-stop.md).
Request acceptance, current OS state and native restoration remain separate.

## Ordinary notebook archives

The paired [notebook archive consumer](manager-notebook-archives.md) adds policy-previewed ordinary notebook export and detached format-4 inspection. Local source/fixture, actual host UI, product interoperability, hosted delivery and physical tablet qualification remain separately attributed in its change results.

## Portable preference files

Both companions provide deliberate preference-file export and Review/Confirm
import under the [consumer specification](../openspec/specs/portable-configuration-companion/spec.md).
The [Manager guide](https://github.com/s116821/ReMarkableBuddiesManager/blob/main/docs/portable-configuration.md)
explains the three-setting scope, private file custody, preserved omitted/empty
declarations and original-only reconciliation. Export download handoff does not
verify a durable/private saved file; saved Config readback does not establish
running settings. No archive/cloud/store initialization follows.
