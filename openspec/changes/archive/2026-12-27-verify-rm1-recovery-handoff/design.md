## Context

The RM1 has a stock editor and a bound sync companion. The existing read-only inspection can already recognize both. The recovery path also needs to establish whether a previously observed pair is still running without relying on the first process or its open files.

## Goals / Non-Goals

Exercise a real cross-process handoff and fail closed on incomplete evidence. This phase grants no unit control, stop, restoration, watchdog, application launch or document authority.

## Decisions

1. Keep the ordinary inspection content-free. Use a separate, fixed development example in an owned private stage. Capture the two strict ServiceBaseline records and broker identity. Their group records bind the boot and cgroup and namespace identities. Bind the result to the stage nonce and a boot-clock deadline.
2. Publish one private file exclusively, flush it and its directory and give the supervisor only a digest. Bind the digest to the directory device and inode, the original file device, inode and change time, and all record bytes. Compute it from the publishing descriptor and recheck it from the retained reading descriptor. Refuse overwrite. A partial file has no successful handoff and must never be accepted as recovery authority.
3. Require the second invocation to receive the externally retained digest, re-read and pin the original file and freshly measure the pair under the original hardware, firmware, kernel and artifact checks. Compare both service baselines, process identities, policy and broker. Recheck the time and file pins before reporting success.

## Risks / Trade-offs

The digest detects accidental substitution against the external supervisor's expected publication. It is not a signature or a defense against a compromised supervisor. A running original pair is distinct from a restored pair. A failed check requires investigation without automatic restart or retry.

## Migration Plan

No installed migration. Inspect only original, already-loaded services. Use a newly created private stage for each rehearsal and remove the observations after checking the result.
