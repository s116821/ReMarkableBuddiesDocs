## Context

Vellum 0.3.2 uses a package database under `/home/root/.vellum` and
`--install-root /` for payload paths. Use the existing Buddy home library path
to avoid placing files on the read-only root filesystem. Vellum tracks the
normal package ownership and device and firmware dependencies. [Vellum's APK wrapper](https://github.com/vellum-dev/vellum-cli/blob/cd3bc9978ec2d037bd5671d17e1043d212f15b9f/src/apk/exec.rs)

## Decisions

- Reuse the existing local tagged source builder plus its separate package
  generation and public-key-only observation. The RM1 selection is exclusive
  to this test-key path. The existing two-target strict receipt stays intact.
- Use exact model and firmware package dependencies and the ordinary ARMv7
  compilation profile with a required public registration. The payload has
  no service, hooks, native library or root-filesystem writes.
- Admit the home executable in the existing wired backup transports using a
  fresh connection-bound tablet sample and the exact local installed database
  ownership record. Keep host-owned fixed paths and amount of output bounded.

## Risks and limits

Offline packaging checks and transport fixtures do not qualify the physical
tablet, authorize device installation or activate Reader on RM1. A stable
source tag containing the public registration support is needed by the local
source build entry point. Production signing and trust remain separate work.
