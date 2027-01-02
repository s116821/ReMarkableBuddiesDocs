# Choose one firmware profile from the verified SDK

Use the exact SDK tag and commit already proven by the source build. Map the
two reviewed releases to their existing payload policies. Never infer a target
from a filename or accept an arbitrary tag as an editor upgrade. Bind both
architectures to the same SDK, but add native files only on ARMv7.

The local builder checks the supplied archive before compiling. A retained
build selects the archive from the verified ARMv7 record. Both paths use the
same staged assembler. Require its plugin and profile hashes to match the
ones compiled into the selected Buddy release. The independent observer
rebuilds the expected files and checks the firmware dependency and signed metadata.
Preserve existing historical proof checks and the default manual workflow.
No new release job, toolchain download, signing service or tablet action is needed.

Source references include the [editor build](https://github.com/s116821/ReMarkableOpenSDK/blob/v0.21.3/native/qt_editor/build.sh)
and [Buddy's Qt package policy](https://github.com/s116821/ReMarkableBuddies/blob/e273a9cd13fb186edf4069ee174614daffa578e5/cicd/deploy/rm2-resident/qt-editor-policy.json).

The [operator guide](https://github.com/s116821/ReMarkableBuddies/blob/e273a9cd13fb186edf4069ee174614daffa578e5/docs/package-build-inputs.md)
covers checkout identity, the older ARM ABI baseline and archive reproduction.
Package assembly alone cannot establish device compatibility.
