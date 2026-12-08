## Implementation and acceptance

- [x] Open or reuse the conversation from the retained source through the ordinary lower-right submission, independently of model completion.
- [ ] Publish the result on that same conversation, including a concise failure reply when appropriate. Preserve the source, existing turns and unrelated pages.
- [x] Verify normal-service event order for a new page and an existing page with a delayed provider, plus post-open failure and navigation away. [Service test results](https://github.com/s116821/ReMarkableBuddies/pull/227#issuecomment-7157362340)
- [ ] Verify the stable release entry point opens a new or existing conversation before its first provider request and sends zero requests on a refused opening.
- [ ] Verify the signed build on the development tablet and record gesture release, visible page opening, first provider dispatch and visible reply.
- [ ] Sync the verified requirements into the canonical specs and archive this change with its implementation delivery.
