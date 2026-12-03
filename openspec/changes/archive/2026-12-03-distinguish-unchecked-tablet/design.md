## Context

The renderer starts in the same state used for a confirmed setup failure. The explicit read is the first point at which a local helper or Electron can report whether its configuration, cable and tablet are usable.

## Goals

Display what the host actually knows before and after a read. Retain immediate setup advice on a static site that cannot use the local helper.

## Decisions

Use a renderer-only initial state. The browser already restricts its wired read to HTTP on the loopback IPv4 address. Reuse that predicate to identify where a read can be requested. The desktop can request a read through its existing adapter. Neither fact establishes that a helper is running, a key is configured or a tablet is attached.

Keep errors driven by host results. An explicit disconnect clears the observation and needs no failure message.
