# Tasks

- [x] Select the reviewed SDK pair in local and strict input builds and retain the historical default.
- [x] Reuse the Qt assembly path and match signed tags, firmware, recovery files and observer metadata to that selection.
- [x] Verify the pinned editor rebuild and existing CI controls for matching and mismatched inputs. Keep release execution separate.
- [x] Review the paired changes, sync the package specification and archive this change.

[Buddy #698](https://github.com/s116821/ReMarkableBuddies/pull/698) carries the implementation.
The [release checks](https://github.com/s116821/ReMarkableBuddies/actions/runs/50975623097/job/157371397785)
passed for the combined preview. Rebuilding the pinned Qt editor and staging
the [existing ARM build](https://github.com/s116821/ReMarkableBuddies/actions/runs/50961605771)
reproduced all seven resident files. The two retained license and provenance
digests also matched. Changing either the plugin or profile pin failed staging.
This comparison does not qualify or publish a release.
