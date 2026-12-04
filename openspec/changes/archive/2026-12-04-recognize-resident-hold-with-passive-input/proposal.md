## Why

A keyboard can report an LED change or a timestamp while the user holds Buddy’s trigger. Treating that report as a second user action can discard a deliberate hold.

## What Changes

Use the same meaning of user input from the start of a resident gesture through request completion. The existing gesture duration, corner, page ownership and independent history controls keep their current behavior.
