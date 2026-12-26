# Reader on reMarkable 2 after a firmware update

Start with one handwritten question on the installed build. Record the firmware,
Buddy revision and SDK revision. Follow the same request from finger release
through a visible answer and a saved exchange. Use the first missing result
to choose a comparison below.

## Hardware baseline

On **3.29.2.1**, a [physical hold with SDK v0.21.1](https://github.com/s116821/ReMarkableOpenSDK/blob/v0.21.3/docs/native/resident-components.md#native-append-on-32921)
added page 2 to a one-page notebook. Buddy selected it before the model call
and preserved the original ink. Recognition failed and the new page showed
an error. That run demonstrated append and selection. It left a correct answer,
insertion between ordinary pages and reuse of an existing conversation unverified.

## Notebook paper after an update

Check the paper named in the page table against the tablet's installed
`/usr/share/remarkable/templates/templates.json` and corresponding files.
On 3.29.2.1 the registry lists `Blank` without a separate background file.
The patterned papers use `.template` files, including `P Lines medium`.
An older test notebook that supplies `Blank.svg` misses this difference.

For a current-page question the editor supplies the image. For an explicit
[whole-notebook note](../openspec/specs/large-writer-notebooks/spec.md#requirement-installed-whole-notebook-writer-admits-complete-saved-originals),
check a notebook containing handwriting on both Blank and lined paper.
Verify that Writer keeps the original order and ignores the printed lines.
A blank background says nothing about the ink. Missing page data must still
prevent an incomplete draft. Check the saved originals again before export.

## Find the matching check

The release replay uses [Buddy `55faa2b4`](https://github.com/s116821/ReMarkableBuddies/blob/55faa2b4002c2fdedcda3b07ad7f3ee6815ec31c/src/simulator/device.rs#L803-L853).
The other checks use [Buddy `0a3ce3dd`](https://github.com/s116821/ReMarkableBuddies/blob/0a3ce3dd41b17ad29e6d681edef4d2a2e5a91e96/docs/simulator.md)
and OpenSDK v0.21.3.

| Symptom | Where to compare | What still needs hardware |
| --- | --- | --- |
| Nothing happens on release | Use [interrupted hold](https://github.com/s116821/ReMarkableBuddies/blob/521afd02bbc68c4dd899efee428f81c30f603096/docs/simulator/scenarios/interrupted-hold.json) with `trigger_on_release`. The final hold settles across the old boundary inside the 88-unit target. A press that leaves the new target stays canceled even if it returns. The standalone timer can fire while the finger is down. The [input observer](https://github.com/s116821/ReMarkableBuddies/blob/0a3ce3dd41b17ad29e6d681edef4d2a2e5a91e96/src/device/input_observer.rs#L1083-L1110) covers a repeat during handoff. | Hold the lower-right corner for two seconds and release. The log entry `reason=left-corner` means the contact started inside the selected corner and moved outside it before release. A second hold during an active request should leave it running. |
| A page was added but the view stayed put | The [SDK mock](https://github.com/s116821/ReMarkableOpenSDK/blob/v0.21.3/src/mock.rs) can select the new page or keep the source selected. The [Qt page-order fixture](https://github.com/s116821/ReMarkableOpenSDK/blob/v0.21.3/native/rm2_3_28_0_172/reader_insertion_post_order_fixture.cpp) uses test objects. | Compare the new page ID and order with the selected ID and the visible page. An insertion callback alone cannot establish selection. |
| A notebook already has a next page | The [Buddy workflow scenarios](https://github.com/s116821/ReMarkableBuddies/blob/0a3ce3dd41b17ad29e6d681edef4d2a2e5a91e96/src/workflow/resident_source/tests/shared_source_submission.rs#L3399-L3459) model a bound neighbor, ordinary ink, typed content and a long notebook. | Reuse a bound conversation without another page. For an ordinary neighbor, insert between the pages. Verify both originals and their order after reopening. A swipe at the end cannot test middle insertion. |
| A conversation opened without an answer | The [provider ordering check](https://github.com/s116821/ReMarkableBuddies/blob/0a3ce3dd41b17ad29e6d681edef4d2a2e5a91e96/src/workflow/resident_source/tests/shared_source_submission.rs#L3683-L3781) models opening, source readback and provider failure. | Compare release, visible page change, first provider request, visible response and saved response separately. Check the actual answer after reopening. |

The [3.28 simulator timings](https://github.com/s116821/ReMarkableBuddies/blob/0a3ce3dd41b17ad29e6d681edef4d2a2e5a91e96/docs/simulator.md#fidelity-and-hardware-boundary)
are virtual. Measure elapsed time on the device and distinguish page creation
from reuse. Record a changed observation against the exact firmware revision
before adjusting a fixture. Keep notebook contents and credentials out of reports.
