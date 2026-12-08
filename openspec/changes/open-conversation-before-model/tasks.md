## Implementation and acceptance

- [x] Open or reuse the conversation from the retained source through the ordinary lower-right submission, independently of model completion.
- [ ] Publish the result on that same conversation, including a concise failure reply when appropriate. Preserve the source, existing turns and unrelated pages.
- [x] Verify that the combined service observes a new or existing conversation by first provider dispatch, keeps post-open failures in that conversation, and preserves a different page after navigation away. [Service test results](https://github.com/s116821/ReMarkableBuddies/pull/227#issuecomment-7157362340)
- [ ] Verify the stable release entry point opens a new or existing conversation before its first provider request and sends zero requests on a refused opening.
- [ ] Verify the signed build on the development tablet and record gesture release, visible page opening, first provider dispatch and visible reply.
- [ ] Sync the verified requirements into the canonical specs and archive this change with its implementation delivery.
