## 1. Bind generation and delivery to the original page

- [x] Keep the original notebook, page and exchange through model completion after foreground navigation.
- [x] Preserve the actual answer for its original destination, without a cancellation message or input to the other notebook.
- [x] Exercise switching notebooks during recognition and answer generation. Verify that a reply stays with its original page and an independent edit survives. [Application regression](https://github.com/s116821/ReMarkableBuddies/actions/runs/47616781018/job/145978643755)
- [ ] Verify that deleting the original destination cannot redirect the answer to another page.
- [x] For a saved typed follow-up, verify one answer when B stays open, when the user returns to unchanged A, and when A has been edited. [Application tests](https://github.com/s116821/ReMarkableBuddies/pull/340#issuecomment-7453132011)

## 2. Verify delivery

- [ ] Continue A using a reply saved while B was open. Check the actual follow-up prompt, exclusion from B, and the original delivery state after reopening the store.

- [x] Run the application regression and its ordinary CI build. [Combined preview checks, build and integration](https://github.com/s116821/ReMarkableBuddies/actions/runs/47619216901)
- [ ] Handwritten preview on the RM2: from a one-page notebook, hold the lower-right corner once. Verify the adjacent conversation page opens before the model call and displays the answer. This is sufficient for the first hands-on preview.
- [ ] Separately verify that a page-addressed writer places one reply on the original page while a second notebook stays open. Record the tested firmware.
