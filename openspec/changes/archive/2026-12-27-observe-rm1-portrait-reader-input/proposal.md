## Why

Buddy has no first-generation device identity. A generic screen fallback assumes the rotated second-generation layout. The first-generation panel exposes padded portrait pixels and a touch controller with inverted axes. Reader development needs a way to observe both on the actual device before enabling any native actions.

## What Changes

Recognize the first-generation tablet, qualify a narrow read-only Linux profile for firmware 3.29.1.0, and exercise its screen and touch paths through development examples and a bounded opt-in saved-source preflight. Keep all other device profiles separate. Preserve existing restrictions on native editing and installation.

## Capabilities

### Modified Capabilities

- `platform-runtime` adds isolated portrait observation on reMarkable 1.
- `tablet-io` defines the model-specific interfaces, explicit offline RM2 mapping and refusal behavior.

## Impact

The [Buddy implementation](https://github.com/s116821/ReMarkableBuddies/pull/740) owns device detection, capture and input reduction. The [SDK hardware evidence](https://github.com/s116821/ReMarkableOpenSDK/blob/2ee29d61400a8168778f6896d3816e51a5caee66/docs/rm1-framebuffer-capture.md) defines the observed profile and its limits. No wire format, package, release, account, Manager or SDK pin changes.
