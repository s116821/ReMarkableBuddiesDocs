## Implementation and verification

- [x] Distinguish initial, missing setup, observed and explicitly disconnected states in the shared UI.
- [x] Exercise startup and result handling through the existing host and browser checks.
- [x] Verify the candidate against a wired tablet and record the exact build.
- [x] Sync the foundation specification and archive this completed change.

## Verification

The packaged browser read the physical RM1 through its Linux USB helper and cleared the connection on Disconnect. The standalone browser showed setup guidance. The Windows and Linux integration jobs passed at `cd7d7f0`. The Linux desktop launch limitation on Ubuntu 24.04 is recorded in the wired observation guide. [Physical results](https://github.com/s116821/ReMarkableBuddiesManager/pull/102#issuecomment-7376440877) · [Hosted checks](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/47088476938)
