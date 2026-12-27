## Context

In an isolated systemd 259.5 guest with stand-in services, a direct automatic restart replaced the editor while the older sync stayed active and retained its broker name. The healthy RM1 starts the editor before sync. Merely comparing two fresh observations would miss a failure completed before the first sample.

## Goals / Non-Goals

Reject inconsistent service history at first capture and changes while Reader waits or prepares both local requests. Preserve the fixed observation reports. This cannot establish uninterrupted visibility, foreground page identity, independent recovery or restart safety.

## Decisions

1. Read the unsigned automatic restart count from each already loaded service alongside its measured policy. Require zero. Compare distinct invocation identities and nonzero monotonic start times in strict editor-before-sync order. Counters may be reset, so retain both the ordering check and the existing process, group and broker checks.
2. Share the loaded checks between original-pair inspection, cross-process verification and Reader. Keep expensive file pinning in the original-pair operations. Keep the published record format unchanged. Each new observation must qualify independently.
3. Capture before accepting Reader input. Guard the saved-source samples and render with the retained pair and repeat the quiet-input check after service inspection. Bound each observation, keep the release wait independent and return only fixed errors. Do not poll services throughout the wait.

## Risks / Trade-offs

A healthy manual rearrangement or earlier automatic restart can cause conservative refusal. Neither the order nor a zero counter proves a shared initial transaction. Sampling is historical. The guest establishes a failure mode in isolation and cannot qualify vendor behavior on hardware.

## Migration Plan

Use the same development commands and discard stale observations. A refusal requires investigation without automatically restarting either service. No migration or stock policy change is required.
