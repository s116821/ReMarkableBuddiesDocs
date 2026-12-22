# Contributing

Use the [repository manifest](repositories.json) to find the right project. Manager owns the desktop and browser UI, Buddy owns tablet behavior, and Docs holds shared product specifications. Discuss proposed behavior in a public GitHub issue or pull request.

## Docs-only starting point

Install Git and Python 3.11+ using normal platform tools; no Python packages are needed.

```text
git clone https://github.com/s116821/RemarkableBuddiesDocs.git
cd RemarkableBuddiesDocs
python scripts/workspace.py
```

Windows may use `py -3` instead of `python`. Commands work in PowerShell, cmd, bash and zsh. Quote paths with spaces. Workspace setup only needs Git and Python.

The existing Docs CI runs the workspace regression suite and documentation checks.

Select only what the task needs; default component destinations are siblings of Docs:

```text
python scripts/workspace.py rust --dry-run
python scripts/workspace.py rust
python scripts/workspace.py manager
python scripts/workspace.py --all
```

No arguments lists the directory without cloning. Docs tasks require no components. Rust tasks read its AGENTS.md and local-development guide and install the supported Rust toolchain. Manager tasks read its AGENTS.md/README for supported Node and dependency setup. Build and run from the component checkout using its current instructions and the development-validation workflow below.

## Existing clones, worktrees and forks

Default sibling roots are discovered automatically. Supply explicit paths for custom layouts and linked worktrees:

```text
python scripts/workspace.py rust --path "rust=C:/work/reader task"
python scripts/workspace.py manager --workspace "C:/work/companions"
python scripts/workspace.py rust --url rust=https://github.com/YOUR-NAME/ReMarkableBuddies.git
python scripts/workspace.py rust --path "rust=C:/work/my-fork" --url rust=https://github.com/YOUR-NAME/ReMarkableBuddies.git
```

Any remote matching canonical upstream or the explicit override permits reuse, including a fork with an `upstream` remote. Git detects linked worktrees with `.git` files. Setup never fetches, changes branches, resets, cleans or modifies existing work, including dirty clones. All selected paths are checked before cloning. Unrelated directories, nested repository paths, overlapping destinations and wrong remotes fail without overwriting anything. Network failure can leave an incomplete new clone; inspect it or use a new destination. Setup never deletes directories.

Manual equivalents are ordinary `git clone URL PATH`, `git remote add upstream CANONICAL_URL`, and `git worktree add -b TOPIC PATH BASE`. Select BASE explicitly from the intended reviewed branch; never overwrite a dirty checkout. Fork PRs and local checks require no canonical write access.

## Repository layout and CI maintenance

Keep examples in `docs/examples/`, deployment and release inputs in `cicd/`, and
helper programs in `scripts/`. Conventional root manifests/build entry points and
GitHub discovery files retain their normal locations. Executable examples and
fixtures remain application-relevant even when they live under `docs/`.

Prefer maintained community Actions at reviewed immutable revisions and direct
workflow steps for ordinary CI orchestration. Keep custom helpers for substantive
project-specific build, packaging or release guarantees; do not rebuild and
re-test upstream Action implementations as part of routine application CI.

## Build and workspace hygiene

On every development machine, check build/temp disk headroom and deliberately reuse appropriate active caches and exact-revision validation. At handoff or delivery, delete unused generated outputs instead of moving disposable caches to network storage. Preserve source, lockfiles and useful results; exceptional frozen artifacts need a concrete pending use, owner, revision/hash and expiry or review point.

Coordinate with active owners before cleanup. Retire source only after checking that valuable work is preserved upstream, using the normal Git/worktree lifecycle. Follow the shared [development hygiene checklist](.agents/skills/development-hygiene/SKILL.md) for path/process checks and measured closeout.

## Development validation

When the authorized development tablet is available, test on that tablet. Build
the changed software and exercise the installed service through its normal user
entry point and configured dependencies. For a gesture, use a physical press.
A prepared notebook can supply the input. Follow the same request to its visible
result and any required saved state. Fix failures and repeat the affected flow.

Coordinate one tablet operator. Use local simulators/emulators for useful parallel
work only while that tablet is occupied by another worker; return to hardware for
acceptance when it is free. If a concrete build, connection or runtime problem
prevents a real run, fix or report that problem instead of substituting a simulated
pass. Source preparation and review can continue independently.

Keep automated unit, component and regression checks in the existing CI pipeline;
do not routinely repeat those suites locally. Add meaningful regression coverage
for observed failures and read the checks for the exact submitted revision. Neither
CI success nor simulator output replaces the actual end-to-end acceptance result.

Contributors without an authorized development tablet can use the documented local
tools and clearly identify hardware cases that a maintainer still needs to run.
Documentation-only changes use source/link review and Docs CI; they do not require
a tablet run. Follow the [tablet checklist](.agents/skills/reader-buddy-testing/SKILL.md)
or the applicable [simulator checklist](.agents/skills/reader-simulator-testing/SKILL.md).
For firmware changes, compare [RM2 Reader observations and modeled checks](docs/rm2-reader-firmware-checks.md).
Preserve existing authorization, device ownership, recovery and secret-handling
requirements; this testing order does not expand any held execution scope.

## Routing and linked delivery

| Task | Repositories | Central change |
| -- | -- | -- |
| Docs correction | Docs | Update guidance; behavioral changes need full proposal |
| Rust-only behavior | Docs + Rust | Relevant tablet/reader/platform capability |
| UI-only behavior | Docs + Manager | Manager capability and applicable install/management change |
| Cross-component contract | Docs + affected components | One agreed owner and linked PRs |

For changes to specified behavior, [propose the change in Docs](openspec/README.md) and link the same change ID from each affected PR. Use a descriptive scoped title such as `docs(simulator): explain page turns`. The PR body consists of `# Summary` and concise bullets only. Put the tested code and spec revisions, results, compatibility limits and merge order in PR comments.

Review linked Docs and code PRs together. Verify implementation, sync the canonical contracts, then archive completed changes. Reserve the 1.0 release for integrated product acceptance.

**Squash merge each PR.** The [migration source evidence](docs/migration/README.md) remains verifiable in a shallow clone after squash.

Use [development validation](#development-validation) for relevant implementation changes. Label offline, live-model and native evidence separately; unavailable native checks remain maintainer gates. Preserve source documents and secrets. See [licensing](docs/licensing.md).

## Delivery ownership

Resolve review findings and check CI on the revision being merged. For stacked PRs, compare the remaining diff after each merge, preserve unique changes, and update dependent branches. Merge independently ready changes once review and required checks pass. Verify the merge commit and applicable release checks before reporting a change as shipped.
