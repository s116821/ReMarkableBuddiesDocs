## Context

The stock notebook [page opening contract](../open-conversation-before-model/specs/reader-answer-pages/spec.md) retains saved handwriting and requires the intended adjacent conversation before provider dispatch. The selected [subject memory contract](../../specs/subject-memory/spec.md) already pins the Store, group, registered document, catalog and relevant selected aggregates.

## Decisions

- Carry the approved saved stock handwriting and the confirmed stock-assigned target through the existing selected publication. Preserve stock evidence as stock evidence and SDK captures as SDK evidence. Bind both kinds of capture to their exact origin under their respective admission.
- Query memory through the configured selected receiver after recognition. Scope the query to the validated original document, admit eligible global and document facts under the existing profile and catalog, and preserve the selection and memory pins at provider handoff and consuming publication. Store and display only the resulting reply for the admitted exchange.
- Keep saved page identity, revision and output checks in the stock route. Selected membership and memory supply contextual data, separate from any approval to type. When selection becomes stale, refuse stale publication or output and preserve already durable records.

- Keep the existing ordinary Local-only route on its own configured context. Shared routing uses selected memory only after the registered source and the adjacent conversation have been admitted. Recognition uses the saved handwriting and the existing Reader inputs, with subject memory supplied only to the answer request.
- A newly opened selected page can show the first question and answer through guarded stock output. A previously bound selected page currently keeps the new answer as AwaitingPage because stock cannot safely insert the exchange into its existing text. The same retained outcome applies when fresh-page staging is unavailable. Keeping a reply does not establish that the reply appeared or saved on the page.

## Verification

The mocked-provider fixture exercises the selected request and answer handoff with a supplied stock-opening receipt. It can verify provenance, context, refusal and retained output. The installed stock opening, first-page keyboard output and save require separate evidence. Report modeled results separately from any physical observation.
