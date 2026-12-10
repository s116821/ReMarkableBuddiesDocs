## Implementation and acceptance

- [x] Open or reuse the conversation from the retained source through the ordinary lower-right submission, independently of model completion.
- [x] On a selection, handwriting or provider failure after opening, save one short reply with any verified question. Display it on the original conversation while it is still writable. [Stable service regression](https://github.com/s116821/ReMarkableBuddies/pull/366)
- [ ] Display the saved reply once when the user returns to the conversation after the request has finished. Preserve the original ink, existing turns and unrelated pages.
- [x] Verify in the stable service that a long answer or unsupported character leaves the complete answer in history and shows one short explanation on the same conversation. [Implementation and regression](https://github.com/s116821/ReMarkableBuddies/pull/367)
- [x] Verify that the combined service observes a new or existing conversation by first provider dispatch, keeps post-open failures in that conversation, and preserves a different page after navigation away. [Service test results](https://github.com/s116821/ReMarkableBuddies/pull/227#issuecomment-7157362340)
- [x] Verify the stable release entry point opens a new or existing conversation before its first provider request and sends zero requests on a refused opening. [Stable service checks](https://github.com/s116821/ReMarkableBuddies/actions/runs/47980660546/job/147188965018)
- [ ] Verify the signed build on the development tablet and record gesture release, visible page opening, first provider dispatch and visible reply.
- [x] Verify in the combined service that recognition starts while the new heading save is pending, reply publication checks that heading, and editing or reusing the conversation never causes a duplicate heading or overwritten content. [Buddy #407](https://github.com/s116821/ReMarkableBuddies/pull/407) · [Combined CI](https://github.com/s116821/ReMarkableBuddies/actions/runs/48479640784).
- [ ] On the physical tablet, verify that the new conversation shows its permanent heading as recognition starts, then displays the reply in the same conversation.
- [ ] Verify that native Reader save readback refuses a new exchange appended after older history and still accepts a correctly ordered save, a first exchange after a title, and same-exchange partial progress.
- [ ] Sync the verified requirements into the canonical specs and archive this change with its implementation delivery.
