## 1. Bind generation and delivery to the original page

- [x] Keep the original notebook, page and exchange through model completion after foreground navigation.
- [x] Preserve the actual answer for its original destination, without a cancellation message or input to the other notebook.
- [ ] Exercise switching notebooks during recognition and answer generation, and handle a changed or deleted original destination without redirecting the answer.
- [ ] Apply the same destination rule to an already submitted typed follow-up and verify the saved turn is answered exactly once.

## 2. Verify delivery

- [ ] Run the application regression and its ordinary CI build.
- [ ] From a real RM2 gesture, verify the original page receives the reply once while the new notebook stays open. Document the tested firmware and any outstanding installed capability.
