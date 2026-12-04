## 1. Buddy

- [x] 1.1 Route set, disable and clear through the existing ordinary owner while keeping the offline command, revision checks, atomic readback and private data handling.
- [x] 1.2 Use one immutable preference for each accepted Reader question and Writer generation or refinement across applicable normal routes.
- [x] 1.3 Exercise the actual save while a service is running, a change during a request, the next request, disable/clear, stale or invalid updates and the default case. Preserve source, selection and unchanged transcript behavior.

## 2. Manager

- [x] 2.1 Keep the existing editor and receipt compatible with older installations. Communicate when a verified edit becomes effective without claiming an answer already used it.
- [x] 2.2 Verify save, disable, clear, uncertainty and older-version presentation through the existing shared Manager flow.

## 3. Delivery

- [x] 3.1 Review the coordinated source changes, record their evidence and identify any remaining physical verification separately.
- [x] 3.2 Sync the implemented requirements, validate the central specs and archive this change with the coordinated delivery.

## Verification

The combined Buddy source at `bd8692d3` contains the reviewed tree from #249. Hosted tests exercised a guarded edit with a running Linux Store owner, successive Reader questions and a save during Writer generation. A separate test ran the actual maintenance executable through set, readback, disable and clear. The receiving tests used scripted model responses. [Buddy change and earlier test limitations](https://github.com/s116821/ReMarkableBuddies/pull/249#issuecomment-7287111779) · [Hosted test results](https://github.com/s116821/ReMarkableBuddies/actions/runs/46478864129/job/142060475810)

Manager’s browser and packaged Electron flows showed the next-request, restart-required and disk-only confirmations using a controlled transport. The SSH tests covered the commands for save, disable and clear. Windows and Linux integration passed at `ed7a48d5`. The final source at `eac5aaf8` adds only the user guide correction. A preference save through the wired Manager followed by a Reader or Writer request on supported tablet firmware still needs a physical trial. [Manager review and test coverage](https://github.com/s116821/ReMarkableBuddiesManager/pull/92#issuecomment-7285964568) · [Packaged integration](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/46472864293) · [Final Manager checks](https://github.com/s116821/ReMarkableBuddiesManager/actions/runs/46482965967)
