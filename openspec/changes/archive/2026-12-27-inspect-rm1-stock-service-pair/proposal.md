## Why

A development deployment must be able to verify and restore the original first-generation editor and its companion. The existing preview checks the second-generation executables and requires an installed Buddy service. The RM1 currently has only the vendor pair.

## What Changes

Add an exclusive, read-only service inspection to the existing first-generation development build. Verify the two active services against measured RM1 artifacts and the current sync broker owner before any separate startup work.

## Capabilities

### Modified Capabilities

- `platform-runtime` adds passive first-generation vendor service checks.

## Impact

Only Buddy development admission is affected. No editor or sync restart, package, production platform, installed recovery policy, credentials or cloud operations change.
