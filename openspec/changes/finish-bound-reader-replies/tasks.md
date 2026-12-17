## 1. Bind generation and delivery to the original page

- [x] Keep the original notebook, page and exchange through model completion after foreground navigation.
- [x] Preserve the actual answer for its original destination, without a cancellation message or input to the other notebook.
- [x] Exercise switching notebooks during recognition and answer generation. Verify that a reply stays with its original page and an independent edit survives. [Application regression](https://github.com/s116821/ReMarkableBuddies/actions/runs/47616781018/job/145978643755)
- [x] In the application test, deleting the conversation page during the model call left the handwritten source untouched. Buddy kept one reply for the deleted page and did not insert a replacement. [Hosted Reader test](https://github.com/s116821/ReMarkableBuddies/actions/runs/47664790688/job/146130248412)
- [x] For a saved typed follow-up, verify one answer when B stays open, when the user returns to unchanged A, and when A has been edited. [Application tests](https://github.com/s116821/ReMarkableBuddies/pull/340#issuecomment-7453132011)
- [x] Exercise returning to My files before and during a submitted follow-up in the shared Reader dispatcher. The answer stays bound to A with no answer write. A stock-app restart remains distinguishable from closing a notebook. [Reader change](https://github.com/s116821/ReMarkableBuddies/pull/343) · [Hosted tests](https://github.com/s116821/ReMarkableBuddies/actions/runs/47638290300/job/146046558116)

## 2. Continue a bound Reader conversation

- [ ] Verify a native Reader answer saved together with the next top edit. Reopen the store and recover only the draft. Reject a changed answer, preserve the saved file digest and leave Submit to the editor. [Buddy #564](https://github.com/s116821/ReMarkableBuddies/pull/564)
- [x] Recover an unsent draft on a fresh visit after Store reopen. Check exact submission, preservation of the previous answer and refusal to repeat a retained turn after a lost clear. [Buddy #548](https://github.com/s116821/ReMarkableBuddies/pull/548) · [Hosted checks](https://github.com/s116821/ReMarkableBuddies/actions/runs/49916889265/job/153845031924)
- [x] In the existing application scenarios, verify the first edit saved with a new title, Writer result or terminal notice. The readback kept the actual file digest and earlier text, rejected a changed notice and issued no answer receipt. [Buddy #549](https://github.com/s116821/ReMarkableBuddies/pull/549) · [Fixture correction](https://github.com/s116821/ReMarkableBuddies/pull/550) · [Hosted checks](https://github.com/s116821/ReMarkableBuddies/actions/runs/49933126432/job/153901698057)
- [ ] On the tablet, restart Buddy with unsent text above a saved answer. Check that only explicit Submit sends the text and that the preceding answer stays visible.

- [x] Exercise the ordinary typed receiver with a complete prior answer before a tablet save, an explicit correction, and an earlier accepted question with no answer. Verify exactly one prior answer when eligible and an unchanged delivery outcome. [Linux application and installed-workflow checks](https://github.com/s116821/ReMarkableBuddies/pull/409). These cover prompt construction and stale result refusal after a modeled Submit. Live provider behavior and the installed input handoff remain open.
- [ ] Exercise a later accepted same-page Submit during an installed in-flight model request. Verify native interruption or one cancel-and-restart, both user turns in order, and no late publication. The installed Submit producer and physical acceptance remain open.

## 3. Verify delivery

- [x] After reopening the store, check that A's next typed prompt includes its saved answer exactly once, B's prompt excludes it, and the original delivery state is preserved. [Application change](https://github.com/s116821/ReMarkableBuddies/pull/342) · [Combined application tests](https://github.com/s116821/ReMarkableBuddies/actions/runs/47632909924/job/146029360055)
- [x] Persist the verified question scene digest and original question and binding revisions with the deferred reply. Verify they survive a Store reopen and that stale evidence cannot block saving the reply. [Installed-service and Ledger results](https://github.com/s116821/ReMarkableBuddies/pull/380#issuecomment-7524911454)
- [ ] Verify the stock 3.29 app saving A after Buddy finished typing and the user opened B. Confirm exact delivery once by reading A's original page, with no further keyboard input, focus change, or model call. Check that partial or conflicting saves stay unconfirmed.
- [ ] Deliver the saved reply through the installed service without another gesture or model call. Exercise A → B → answer saved → A, duplicate notifications, independent edits including unsaved edits, and an uncertain prior effect. Verify the original exchange shows the exact reply once on return and B stays untouched. Preserve edits and keep uncertain delivery in reconciliation.

- [x] Run the application regression and its ordinary CI build. [Combined preview checks, build and integration](https://github.com/s116821/ReMarkableBuddies/actions/runs/47619216901)
- [ ] In a one-page notebook on the RM2, hold the lower-right corner once. Verify the adjacent conversation page opens before the model call, displays the answer, and leaves the original handwriting intact.
- [ ] Separately test switching from A to B on the tablet. Verify B stays untouched and the answer appears once on returning to A. Record the firmware. Verify the write while B stays open only if the writer supports background updates by page ID.
