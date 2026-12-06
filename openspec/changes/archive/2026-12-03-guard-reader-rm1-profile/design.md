## Decision

Gate the shared real Reader backend constructor using the exact kernel machine
name also used by the SDK's RM1 evidence tools. Compare the name in full.
Report unsupported hardware before opening legacy input or capture. Leave
other model detection and existing profile checks in place. Offline commands
and the simulator use separate paths and need no model check.

## Verification

Test exact RM1 identity, a known RM2 string and near matches. The physical
profile still needs a supervised test that associates fresh capture with the
known first page, a forward turn and a backward turn. The guard introduces
no input mapping or permission to turn pages.
