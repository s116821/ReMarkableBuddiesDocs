## 1. Buddy behavior

- [ ] 1.1 Keep qualified corner repeats out of interruption and request admission while one released Reader request is active. Preserve the existing guard for unrelated input and integrity loss.
- [ ] 1.2 Keep a held repeat consumed through release across the return to idle, then admit a fresh hold through the existing trigger.

## 2. Verification and delivery

- [ ] 2.1 Verify in Buddy CI that successive short and held repeats leave one request in flight, a repeat held across completion does not replay, and a later fresh hold works. Exercise corner departure, extra contact, external pen and key input, incomplete or unknown frames, and observer loss.
- [ ] 2.2 On the authorized installed RM2, repeat the active Reader corner press before the conversation opens. Verify the original request reaches its result once, a hold across completion does not replay, and a separate later two-second hold and release starts the next request.
- [ ] 2.3 Pair the exact Buddy and Docs revisions, reconcile the evidence, and sync and archive the completed OpenSpec change in the linked delivery.
