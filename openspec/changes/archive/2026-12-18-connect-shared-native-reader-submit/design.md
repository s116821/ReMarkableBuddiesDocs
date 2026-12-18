## Context

The resident editor reports a deliberate Submit on the selected document and page. The shared Reader must use the current shared revision of that conversation. Its existing stock page implementation uses different evidence from the installed editor.

## Decisions

- Arm the existing editor only after the shared answer and saved scene agree. Keep its page, conversation revisions and text together. Reuse the session for the accepted edit.
- Recheck the selected notebook and store before retaining exact text, then acknowledge the matching edit. Require a verified clear on the same visit before showing the question and sending it with its bound history.
- Use the installed source capture for the previous handwritten page. Keep native observations distinct from stock notebook observations throughout admission and reply verification.
- Reuse the existing selected provider, memory, output ownership and saved-reply checks. Give the next explicit question the newly verified transcript. Do not admit a Writer Save through Reader.

## Risks and scope

A changed selection, stale answer or failed clear must leave the retained turn with its original owner. A saved page alone cannot submit. This change covers same-visit Reader continuation. Physical keyboard choices, Writer commands, cross-device reopening and active generation interruption have separate acceptance work.
