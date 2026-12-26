## 1. Resume a saved shared Reader conversation

- [x] Resolve the latest locally confirmed shared answer for the selected page and match its saved scene to the fresh visit.
- [x] Reuse startup and page-change events to restore the opt-in listener. Preserve the live visit through explicit submission.
- [x] Extend the existing shared Reader scenario to check reopening, rejecting changed evidence and retaining the earlier exchange. Verify through the preview pipeline.
- [x] Sync the requirement and archive the change.

The [initial test build](https://github.com/s116821/ReMarkableBuddies/actions/runs/50357779840) exposed a borrow error in the scenario. After the [test fix](https://github.com/s116821/ReMarkableBuddies/pull/594), the [hosted Reader scenario](https://github.com/s116821/ReMarkableBuddies/actions/runs/50358700208/job/155355046692) passed on the original visit and after reopening. This used modeled editor input. Physical keyboard behavior remains unverified.
