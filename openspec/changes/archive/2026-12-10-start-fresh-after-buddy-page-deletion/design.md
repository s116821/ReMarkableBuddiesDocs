## Context

A successful page creation leaves a binding behind when the user later removes the page in the notebook. A subsequent gesture is a new request. A missing current page can also mean the user is looking elsewhere or the previous operation never finished.

## Decisions

- Establish that the earlier creation completed and its bound page was removed before creating another page for the same source. Keep an unresolved old operation associated with its original request.
- Give the new page its own conversation ID. Resolve later holds against that binding, including after restart. Each further confirmed deletion and fresh question can start another conversation.
- Keep the old conversation’s turns and evidence intact. Ordinary memory or retrieval may surface relevant material from it while it exists in the store. A fresh conversation never inherits its predecessor’s turns as its own chat transcript.

## Verification

Exercise creation, deletion and a new hold through the installed Reader entry. Compare conversation IDs, visible content and provider history. Reopen the store, then continue on the replacement page. Cover a moved page and an unresolved previous write separately. The physical firmware check uses the same sequence when the supported RM2 integration is available.
