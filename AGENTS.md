# Ecosystem guidance

Read [CONTRIBUTING.md](CONTRIBUTING.md), [architecture](docs/architecture.md), [roadmap](docs/roadmap.md), and each selected component's AGENTS.md. Use [the manifest](repositories.json) for routing and checks.

All OpenSpec artifacts and workflow assets live here exclusively. Follow [central workflow](openspec/README.md): proposal/design/tasks/deltas before code; linked Docs/code PRs with exact revisions and merge order; verify, sync and archive completed work only. Never archive another lane's unfinished change or label plans as implemented behavior.

Preserve dirty clones and unfinished work in isolated checkouts. Apply the [development hygiene checklist](.agents/skills/development-hygiene/SKILL.md) before heavy builds and at handoff on every development machine.

Use scoped semantic PR titles and begin the body with `# Summary` followed by concise bullets. Put evidence, revision pairs, limitations and review responses in PR comments. Obtain independent review and check CI and bot feedback before merging. Components build and release independently. Reserve 1.0 for the integrated release.

Use squash merges. Follow the [merge guidance](CONTRIBUTING.md#delivery-ownership) for stacked PRs.

OpenSpec skills are in `.codex/skills/`; equivalent manual steps remain supported. Shared testing checklists are in `.agents/skills/`; run component commands from that component checkout. No tablet permission follows from setup or simulator success. Never incidentally pair/sync personal accounts or upgrade firmware. Keep secrets out of tracked files, logs and evidence; protected ignored local/environment configuration remains allowed.

Follow [development validation](CONTRIBUTING.md#development-validation): use the authorized development tablet whenever it is available, with one coordinated operator. Build and run the changed software, exercise the actual workflow and relevant edge cases, and observe the result. Automated component/regression checks run in existing CI. Local simulators or emulators are for parallel development while the tablet is occupied, or contributors without authorized hardware; they are not a prerequisite for an available tablet. Feed hardware failures into CI fixtures without presenting modeled results as product completion. Preserve existing execution scopes and independent recovery.

Before an exploratory run, resolve concrete defects threatening that run or its independent rollback, and freeze and isolate its execution inputs from continuing parallel work. Label exploratory evidence as unqualified; required source, native, merge and release verification still applies.

Put reusable documentation under `docs/` in every repository. Central OpenSpec artifacts remain in their standard `openspec/` structure; conventional root entry files such as README, CONTRIBUTING, AGENTS and LICENSE remain appropriate exceptions.
