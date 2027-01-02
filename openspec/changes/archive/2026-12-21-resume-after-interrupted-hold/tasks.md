## 1. Recover from competing input

- [x] 1.1 Discard the interrupted release and resume listening on a fresh observer.
- [x] 1.2 Cover mixed input, both handoff windows and genuine observation loss in the existing input tests.
- [x] 1.3 Check the paired implementation in CI and validate the synchronized tablet I/O spec.

## Evidence

[Buddy #679](https://github.com/s116821/ReMarkableBuddies/pull/679) merged as [`831089d1`](https://github.com/s116821/ReMarkableBuddies/commit/831089d1bab927976cb01a3d0ffaa39683ba8a8b). [The hosted check](https://github.com/s116821/ReMarkableBuddies/actions/runs/50751322868/job/156608818757) ran `resident_release_handoff_requires_quiet_overlap_without_touch_fallback`. The replay covered a competing key at release, interference on either observer, a mixed Blank Start, a fresh hold and lost input. It did not measure physical touch timing.
