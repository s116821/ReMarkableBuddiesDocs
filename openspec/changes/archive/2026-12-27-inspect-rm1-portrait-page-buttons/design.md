## Context

The approved RM1 on 3.29.1.0 exposes the touch controller at event2 and the five-key GPIO device at event1. A plan describes a potential action. It cannot certify the foreground page or document orientation.

## Goals / Non-Goals

Verify both explicit portrait plans and input hardware together without dispatch. Exclude page selection, live orientation detection, source reads, generic output and service changes.

## Decisions

1. Use the same retained read-only observer throughout. Match the canonical device, major and minor numbers, descriptor identity, name and complete key capability map. Reject ambiguous aliases. Check every key state bit and reject short replies.
2. Open a separate read-only GPIO listener before constructing the observer. Keep it for polling only and verify both descriptors against the same input identity. [Linux 5.4 evdev](https://github.com/torvalds/linux/blob/v5.4/drivers/input/evdev.c#L846-L869) may clear a client’s pending key events when it samples key state. Duplicating that handle would share the same queue. Reject pending contact, queued input, inventory change and interrupted or failed polls. Repeat checks around the SDK calls. A successful check expires with the command.
3. Pin Next to right (106) and Previous to left (105) through the SDK. Refuse any other orientation, action type or assignment. Emit only a fixed result, including when tracing is enabled.

## Risks / Trade-offs

An additional firmware revision or hardware variant may change the observed inventory. A mismatch requires fresh device evidence. Any later page turn needs its own live source, adjacency, cancellation, single-dispatch and completion proof.

## Migration Plan

Enable only with the existing Linux RM1 development feature. Removing that build removes the command. No installed data or settings change.
