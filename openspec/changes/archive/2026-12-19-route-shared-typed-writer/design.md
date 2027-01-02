## Context

[Shared Reader](https://github.com/s116821/ReMarkableBuddies/pull/599) retains each submitted message before clearing the editor. [Reviewed Writer Save](https://github.com/s116821/ReMarkableBuddies/pull/600) works from an existing full Writer draft. The ordinary [typed dispatcher](https://github.com/s116821/ReMarkableBuddies/blob/4e7204ad742c6882ddcb726f35f219f9776a7410/src/workflow/conversation_dispatch/typed_reader.rs#L182-L238) distinguishes a request for a new note from one to revise a specific prior draft.

## Decisions

- Reuse the typed routing contract. Give the model the literal request, available recent conversation and original source. Keep routing output and private instructions out of the displayed conversation.
- Preserve the committed user message and its position. Use the shared selection that owns the displayed question. Only a fresh, current request can start generation. A replacement accepted while routing takes priority.
- Keep the selected note and source together. Refine only the identified current draft in that conversation. A disabled module or missing draft needs a truthful reply instead of an invented note.
- Use the existing displayed question. Write only its response, verify the same visit and complete text, then allow a further question or deliberate Save. Never publish a shortened notice as a reviewed draft.

## Limits

Physical typing, shared provider qualification and a live export remain separate checks. This change concerns typed conversation notes. Whole-notebook preparation and handwritten gestures keep their own routes.
