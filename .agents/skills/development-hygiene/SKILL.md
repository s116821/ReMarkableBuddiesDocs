---
name: development-hygiene
description: Manage build and tablet storage across the ecosystem. Use before heavy builds and when retiring caches, packages, tablet test files or worktrees.
---

# Development hygiene

This shared checklist lives in central Docs and applies on every development machine. Run component commands from the selected checkout. Follow existing task ownership and execution permissions; this skill does not authorize device actions or retries of policy-blocked operations.

## Before a heavy build

- Check free space on the actual build and temporary volumes. Estimate working headroom from comparable builds and expected outputs; use no arbitrary universal quota. Resolve insufficient space before starting.
- Reuse an appropriate active cache when revision, toolchain and concurrent ownership permit; isolate only when needed. Identify its owner and path. Prefer existing validation that covers the exact revision and required checks; rebuild or repeat checks for a concrete change or unresolved concern.
- Preserve the actual build invocation across shells and handoffs. For Cargo, record the toolchain, target directory, target/features, `RUSTFLAGS`, debug profile overrides and incremental setting. Pass required overrides with each command so the build uses the same settings in a new shell. An unintended profile change can rebuild dependencies inside the same directory. If that happens, identify the cause, avoid concurrent replacement builds, and retire redundant outputs after their current use ends.
- When both build and test run in containers, keep executables and scratch archives there through reruns. A task-owned temporary volume can supply the filesystem a test needs. Copy out the useful logs and checksums. Export a binary only when a host, device or release step needs it.

## At handoff or delivery

- Inventory only the named task/component scope. Check active owners and processes before choosing unused Cargo targets/incremental data, `node_modules`, `dist`, package output or review scratch. Coordinate shared storage; do not delete another lane's active cache.
- Preserve source commits and lockfiles, dirty/unpushed work, useful failure logs, test/CI references and hashes. Generated intermediates are not evidence merely because they came from a validation run. Delete obsolete caches rather than moving them to a network drive.
- Retain a binary only for a concrete pending use. Record its exact path, owner, source revision, content hash and expiry or review point; review the exception when that use ends. Preserve genuinely required held inputs without retaining their entire build trees.
- The worker that stages files on a shared tablet owns their cleanup. At handoff, coordinate with the current tablet operator to remove obsolete installers, extracted tools, run archives and temporary captures. Verify any off-device copy needed for evidence, preserve the active install and rollback, and measure free space on the notebook volume after cleanup.
- Before retiring a test notebook, match it to its creation record and check that its owner has finished with it. Use the tablet's recoverable file Trash for the whole notebook. See the [tablet testing checklist](../reader-buddy-testing/SKILL.md) for hands-on handoff.
- Before recursive cleanup on Windows, resolve each exact absolute target and verify it remains inside the named intended scope. Inspect for reparse points and avoid traversal. Use literal paths in one filesystem workflow; do not compose deletion across shells, globally prune caches or retry a policy-blocked operation through another route.
- Treat source/worktree retirement separately from generated-output cleanup. Verify a clean state, relevant commits pushed and preserved on the intended upstream (merged as applicable), and no active owner/dependency. Preserve unmerged or dirty work first. Remove registered worktrees through normal Git lifecycle, without force or blind directory/shared-metadata deletion.

## Closeout

Record exact removed scopes, retained exceptions with review points, and logical file bytes removed. Measure before/after free space on the affected volume separately: other activity, allocation and network storage can make that change differ from logical sizes. Verify preserved source state and retained artifact hashes. State failed/skipped removals honestly; a command exit alone is not a reclaimed-space measurement. Cleanup is bounded task work, not an unattended daemon or a global configuration change.
