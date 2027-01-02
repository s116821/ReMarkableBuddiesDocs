## Implementation

- [x] Save a local comparison point for confirmed shared Reader answers and check it on a fresh visit.
- [x] Exercise the actual selected Reader path with unsent text, a changed answer, missing page placement and a changed editor session. Check the hosted build and package integration.
- [x] Sync the shared editor requirement and archive this change with the implementation evidence.

[Buddy #620](https://github.com/s116821/ReMarkableBuddies/pull/620) landed in the combined preview at `9635ec15683cfac8511bcf59cd01e7f10d0ac5f2`. The [hosted Reader scenario](https://github.com/s116821/ReMarkableBuddies/actions/runs/50500478423/job/155822586408) recovered a partial draft saved with the answer and a later multiline edit. It refused a changed answer, missing page placement and a different editor session. The [ARM build and package integration](https://github.com/s116821/ReMarkableBuddies/actions/runs/50500478423) passed.

The fixture uses the selected conversation store with modeled editor events and saved pages. It supplies the clean transcript for comparison. Physical typing, a service restart and submission from the restored draft remain unverified.
