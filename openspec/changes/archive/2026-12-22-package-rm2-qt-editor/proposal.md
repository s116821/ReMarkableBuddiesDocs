# Package the RM2 Qt editor

## Why

The [combined Buddy preview](https://github.com/s116821/ReMarkableBuddies/pull/423)
uses a Qt editor on firmware 3.29.2.1. Its manual preview staging path checks
the right files, but the test-key package builder accepts only the earlier
3.28.0.172 bundle. A verified build of the new editor cannot enter that path.

## What changes

Reuse the preview payload builder in the two existing test-key entry points.
Keep the older SDK selection available and the hosted build manual. This
change covers package preparation and verification. It does not publish
artifacts or qualify a release, signing identity or device installation.
