## Context

The measured editor wants its sync companion. The companion binds to the editor and follows it. The editor has an OnFailure dependency, even though its direct FailureAction is none. Inspection of the referenced vendor script found reboot requests. Sampling live identities alone does not establish whether an experiment can recover independently.

## Goals / Non-Goals

Make the risk visible before a developer considers a handoff. Rehearse the decision order without changing services. No actual startup, stop request, suppression of vendor policy, watchdog claim, production admission or launch token is part of this change.

## Decisions

1. Read the fixed policy subset of both already loaded units on either side of the original-pair measurement. Match the measured completion dependencies and job modes, all direct actions and restart policies. Missing, inconsistent or unsupported policy fails the observation. Do not query the named failure service or follow any dependency.
2. Give both the inspection and the second handoff process a fixed restart disposition alongside healthy identity. Treat any completion dependency, direct action or automatic restart as incompatible with a controlled experiment. Even a neutral policy cannot establish restart authority. Keep the published record format unchanged.
3. Exercise a closed decision model in the existing hosted test suite. Refuse unsafe admission before a stop intent. Separate pre-admission expiry from recovery of an interrupted actor. Require independent actor termination and both original groups drained before an editor start. The editor owns dependency-driven sync startup. Record one exclusive start claim before submitting and never replay an uncertain attempt. A restored result requires both matching services and broker ownership. Test doubles cannot name or operate system units.

## Risks / Trade-offs

A transition during sampling may cause conservative refusal. A read-only observation is historical. A simulated sequence does not establish independent PID1 behavior, native rollback or the safety of an alternate vendor policy. The tablet's two stop intervals may be consecutive. An eventual actor and recovery service require independent absolute deadlines.

## Migration Plan

Existing development output gains a restart disposition. A previous success without this field does not describe restart risk. No persistent device change is needed.
