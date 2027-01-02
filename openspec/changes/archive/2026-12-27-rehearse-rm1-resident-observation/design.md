## Context

The first-generation tablet runs Qt 6.10.3. Buddy already owns the SDK handshake, runtime checks and read-only request path. Its normal Qt launch assumes a vendor companion and an editor plugin. The SDK fixture instead needs an offscreen child without any vendor companion.

## Goals / Non-Goals

Measure the actual ARM Rust-to-Qt path without exposing an alternate installed mode, controlling a service, modifying the SDK fixture, reading a tablet document, emitting input or making a network request. A successful synthetic Observe confers no live editor, render or effect capability.

## Decisions

- Require the existing development feature and a dedicated no-argument example. Use a fresh private scratch directory and a separate empty store. Bind the exact fixture, profile and plugin by digest before launch. Accept no caller-selected application, plugin, companion, store or Qt backend.
- Preserve the existing runtime ownership and transport checks. Use a private launch selection for the offscreen, software-rendered child only. Never widen the existing production environment allowlist.
- Wait for the fixture's focus acknowledgement in addition to authenticated transport readiness. Send one Observe under an absolute deadline. Compare the synthetic document, page 18 and all 20 ordered IDs.
- Retire the connection, send the fixture's quit request and require its unchanged-selection check and normal zero exit. Keep bounded fallback cleanup on error. Signal, timeout or uncertain cleanup prevents success.

## Risks / Trade-offs

The fixture's application and plugin hashes are specific to the reviewed ARM build. A different build needs independent review before admission. A combined host build or an isolated tablet pass cannot prove the stock application accepts this plugin.

## Migration Plan

No installed migration. Remove the temporary, supervised fixture directory only after all owned processes have exited. Preserve aggregate receipts independently of the scratch store.
