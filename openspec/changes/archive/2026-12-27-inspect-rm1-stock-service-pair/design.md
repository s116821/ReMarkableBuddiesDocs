## Context

The measured RM1 runs firmware 3.29.1.0 and kernel 5.4.70-v1.6.4-rm10x. Its system manager exposes a unified control group tree. The vendor editor and sync application have independently measured identities. The fact that a unit definition is shared with an RM2 is insufficient to establish binary compatibility.

## Decisions

Expose `--rm1-inspect-services` only with the opt-in observation feature on Linux, before ordinary application setup. Use the existing service baseline, process and broker observations. For the pair use GetUnit to read only services that are already loaded. Preserve the existing LoadUnit path for ordinary recovery of inactive units.

Check both active process incarnations, the running images and arguments, pinned executables, fragments and overrides, kernel, platform and broker owner within a bounded interval. Repeat freshness checks around the expensive work and revalidate the same files and process groups. Report a fixed status or fixed refusal stage only. No paths, identifiers or process environment are returned.

## Risks and rollback

This is historical evidence. Even matching services may change immediately after sampling. The command cannot grant authority to stop a service, load a plugin, update a tablet or produce a launch record. Retire the temporary executable after the trial. Admission and independent recovery for a controlled startup remain separate work.
