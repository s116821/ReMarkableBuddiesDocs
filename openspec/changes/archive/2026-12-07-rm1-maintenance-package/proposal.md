## Why

The existing tablet-owned Drive flow needs Buddy's maintenance executable on the
REM-52 test RM1. The resident package targets a different device and firmware.

## What changes

- Add an opt-in service-free local Vellum test-key package for RM1 3.29.1.0.
- Enable the connected Manager backup path to select that installed executable.
- Preserve ordinary and RM2 resident packaging and existing release workflows.

## Capabilities

- Modified `package-build-inputs` to specify the local profile and its wired use.

## Impact

Buddy's existing APK builder and Manager's existing wired backup transport.
[REM-41](https://linear.app/magentumdragon/issue/REM-41) owns packaging.
[REM-52](https://linear.app/magentumdragon/issue/REM-52) owns connected backup.
