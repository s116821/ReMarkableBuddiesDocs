## Verification and delivery

- [x] Reproduce the generic result on Windows with a connected adapter reporting Code 10.
- [x] Report the specific failure through the wired observer and the shared Tablet view.
- [x] Check the real failure path and cover unplugged, mismatched and inconclusive results in the existing tests.
- [x] Verify the linked implementation, sync the canonical spec and archive the change.

On Windows, the configured adapter was physically connected and reported Code 10. The previous observer returned `disconnected`. In the CI-built browser, **Read tablet state** displayed **Tablet USB adapter failed to start** and directed the user to Device Manager. No tablet observation was produced and no outgoing connection was attempted. [Physical browser check](https://github.com/s116821/ReMarkableBuddiesManager/pull/108#issuecomment-7460844919) · [Hosted integration checks](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/47672866635)
