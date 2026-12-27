## 1. Separate service health and recovery

- [x] 1.1 Require consistent loaded completion policy for both original services and expose a fixed restart block in both observation paths.
- [x] 1.2 Model clean and interrupted independent recovery, including expired admission, actor loss, incomplete group drain, lost acknowledgement, missing sync and unconfirmed broker.
- [x] 1.3 Verify that the real RM1 still reports the healthy original pair and the restart block. Keep all service and reboot paths untouched.

## 2. Deliver

- [x] 2.1 Review the change, check CI, validate the specification and archive only the diagnostic and modeled behavior.
