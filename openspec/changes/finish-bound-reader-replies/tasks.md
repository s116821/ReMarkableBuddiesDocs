## 1. Bind generation and delivery to the original page

- [x] Keep the original notebook, page and exchange through model completion after foreground navigation.
- [x] Preserve the actual answer for its original destination, without a cancellation message or input to the other notebook.
- [x] Exercise switching notebooks during recognition and answer generation. Verify that a reply stays with its original page and an independent edit survives. [Application regression](https://github.com/s116821/ReMarkableBuddies/actions/runs/47616781018/job/145978643755)
- [x] In the application test, deleting the conversation page during the model call left the handwritten source untouched. Buddy kept one reply for the deleted page and did not insert a replacement. [Hosted Reader test](https://github.com/s116821/ReMarkableBuddies/actions/runs/47664790688/job/146130248412)
- [x] For a saved typed follow-up, verify one answer when B stays open, when the user returns to unchanged A, and when A has been edited. [Application tests](https://github.com/s116821/ReMarkableBuddies/pull/340#issuecomment-7453132011)
- [x] Exercise returning to My files before and during a submitted follow-up in the shared Reader dispatcher. The answer stays bound to A with no answer write. A stock-app restart remains distinguishable from closing a notebook. [Reader change](https://github.com/s116821/ReMarkableBuddies/pull/343) · [Hosted tests](https://github.com/s116821/ReMarkableBuddies/actions/runs/47638290300/job/146046558116)

## 2. Verify delivery

- [x] After reopening the store, check that A's next typed prompt includes its saved answer exactly once, B's prompt excludes it, and the original delivery state is preserved. [Application change](https://github.com/s116821/ReMarkableBuddies/pull/342) · [Combined application tests](https://github.com/s116821/ReMarkableBuddies/actions/runs/47632909924/job/146029360055)
- [x] Persist the verified question scene digest and original question and binding revisions with the deferred reply. Verify they survive a Store reopen and that stale evidence cannot block saving the reply. [Installed-service and Ledger results](https://github.com/s116821/ReMarkableBuddies/pull/380#issuecomment-7524911454)
- [ ] Connect a supported selection notification and fresh foreground write admission to the installed service. Verify the live editor revision and answer insertion point before any input. Exercise A → B → answer saved → A, duplicate notifications, an incompatible edit including an unsaved edit, and an uncertain prior effect. Verify one delivery for the eligible visit, zero effects to B and no further model call.

- [x] Run the application regression and its ordinary CI build. [Combined preview checks, build and integration](https://github.com/s116821/ReMarkableBuddies/actions/runs/47619216901)
- [ ] In a one-page notebook on the RM2, hold the lower-right corner once. Verify the adjacent conversation page opens before the model call, displays the answer, and leaves the original handwriting intact.
- [ ] Separately test switching from A to B on the tablet. Verify B stays untouched and the answer appears once on returning to A. Record the firmware. Verify the write while B stays open only if the writer supports background updates by page ID.
