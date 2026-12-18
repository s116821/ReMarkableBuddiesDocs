## Context

A saved assistant answer permits an ordinary follow-up. An unfinished question has no such answer. The live Reader alone can identify the displayed question and the selected revision that claimed it.

## Decisions

- Reuse the existing explicit Submit listener on the saved question in the same editor visit. Ordinary typing, navigation, saves and Writer Save commands have no authority to replace a Reader request.
- Match the exact selected document, conversation, binding, user turn, revision and page. Carry the live proof only while that request is pending. Keep the normal saved-answer check for idle or reopened pages.
- Commit the next question before acknowledging its draft. Interrupt the owned request, join it, verify the same page again and use the retained question once. The existing recent history supplies the previous question and the bound source supplies its images.
- Preserve the original selection and provider checks. A changed page or failed clear cannot send a replacement. Do not infer an answer from a question or a late result.

## Scope and risks

A crash after acceptance can leave the edit visible. It does not grant permission to resend it. Hardware shortcut qualification and full cancellation acceptance remain separate. This increment covers application routing and storage under the existing [Reader cancellation rules](https://github.com/s116821/ReMarkableBuddiesDocs/blob/9ea461d1b0f6e065e798cbcb46e8e42affd638cb/openspec/changes/finish-bound-reader-replies/specs/reader-cancellation-integration/spec.md#requirement-a-later-reader-submit-supersedes-an-unfinished-generation-in-the-same-conversation).
