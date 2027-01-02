## 1. Buddy behavior

- [x] 1.1 Keep qualified corner repeats out of interruption and request admission while one released Reader request is active. Preserve the existing guard for unrelated input and integrity loss.
- [x] 1.2 Keep a held repeat consumed through release across the return to idle, then admit a fresh hold through the existing trigger.
- [x] 1.3 Widen the shared corner to 88 virtual units and exercise a hold that crosses the old edge, a departure beyond the new edge, and a repeat in the added area.

## 2. Verification and delivery

- [x] 2.1 Verify in Buddy CI that successive short and held repeats leave one request in flight, a repeat held across completion does not replay, and a later fresh hold works. Exercise corner departure, extra contact, external pen and key input, incomplete or unknown frames, and observer loss.
- [ ] 2.2 On the authorized installed RM2, repeat the active Reader corner press before the conversation opens. Verify the original request reaches its result once, a hold across completion does not replay, and a separate later two-second hold and release starts the next request.
- [x] 2.3 Confirm that the widened two-second trigger opens the conversation on release. On RM2 firmware 3.29.2.1, two physical holds with [Buddy pre40](https://github.com/s116821/ReMarkableBuddies/commit/bf75909a70d09ac092de120d4e4c79a9561d3b9c) opened an existing conversation and a newly inserted page. [Opening times and delivery limits](../open-conversation-before-model/tasks.md#rm2-opening-times). The holds were separate requests. The repeat check in 2.2 remains open.
- [ ] 2.4 Pair the exact Buddy and Docs revisions, reconcile the evidence, and sync and archive the completed OpenSpec change in the linked delivery.
