## 1. Bind generation and delivery to the original page

- [x] Keep the original notebook, page and exchange through model completion after foreground navigation.
- [x] Preserve the actual answer for its original destination, without a cancellation message or input to the other notebook.
- [x] Exercise switching notebooks during recognition and answer generation. Verify that a reply stays with its original page and an independent edit survives. [Application regression](https://github.com/s116821/ReMarkableBuddies/actions/runs/47616781018/job/145978643755)
- [ ] Verify that deleting the original destination cannot redirect the answer to another page.
- [ ] Apply the same destination rule to an already submitted typed follow-up and verify the saved turn is answered exactly once.

## 2. Verify delivery

- [ ] Run the application regression and its ordinary CI build.
- [ ] Handwritten preview on the RM2: from a one-page notebook, hold the lower-right corner once. Verify the adjacent conversation page opens before the model call and displays the answer. This is sufficient for the first hands-on preview.
- [ ] Separately verify that a page-addressed writer places one reply on the original page while a second notebook stays open. Record the tested firmware.
