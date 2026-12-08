## RENAMED Requirements

- FROM: `### Requirement: Reader ownership loss cancels provider wait`
- TO: `### Requirement: A Reader request belongs to its original conversation page`

## MODIFIED Requirements

### Requirement: A Reader request belongs to its original conversation page

Reader SHALL keep an accepted question bound to its captured source, original notebook, conversation page and exchange. Changing the foreground notebook or returning to My files SHALL allow the bound model request to finish. The answer SHALL be delivered only to that destination. A foreground-only backend SHALL keep the exact answer available for delivery when it cannot address the original page, without reopening the notebook, typing into another page, or claiming a successful page write. An explicitly canceled request or invalidated source capture SHALL use the existing cooperative cancellation path.

#### Scenario: Open notebook B while the answer for A is pending

- **WHEN** a question started in notebook A has a bound conversation page and the user opens B before the provider responds
- **THEN** the answer remains associated with the same exchange in A, ordinary navigation does not start another provider request, and B stays visible and unchanged.

#### Scenario: The original conversation page was deleted or independently edited

- **WHEN** an answer arrives for a destination that was deleted or changed incompatibly
- **THEN** Buddy retains the answer with its original exchange, preserves the user's edits, and does not substitute the currently displayed page or a neighboring page.

#### Scenario: Leave immediately after submitting a typed follow-up

- **WHEN** the composer has saved the user's follow-up in conversation A and the user opens notebook B before the provider call or its reply
- **THEN** Reader answers that saved turn once, keeps both turns attached to A's conversation page, and leaves B visible and unchanged.

#### Scenario: Return to the original conversation before its typed reply arrives

- **WHEN** the user returns to A and the writer can verify the original page and unchanged question on this visit
- **THEN** Reader places the reply once on A using the current visit, without another provider request.

#### Scenario: Continue the conversation after its reply was saved while away

- **WHEN** Reader saved an answer for A while B was open and the user types a follow-up in A's bound conversation
- **THEN** Reader includes that answer once in A's history within the usual context limits. B's requests cannot use it. Reading the answer for context preserves its pending page-delivery state.

#### Scenario: Return after the reply has finished

- **WHEN** the user returns to A after Reader saved its reply while B was open, and the adapter verifies the current visit and unchanged destination
- **THEN** Reader delivers the saved reply once to the original exchange using the current visit, without another model call or user action. A duplicate notification has no effect. An unverified destination, incompatible edit or uncertain prior write leaves the reply pending or in reconciliation.

#### Scenario: Explicit cancellation

- **WHEN** the request is explicitly canceled during recognition or answer generation
- **THEN** Reader records the cancellation, stops and joins the provider worker, preserves the captured request and any verified interpretation, and discards late responses without starting another request.

#### Scenario: The service or session owning the request is lost

- **WHEN** the request guard detects loss of the owning service or session while the provider is withholding its recognition or answer response
- **THEN** Reader cancels and joins the provider worker and returns while the response is still withheld. It records the cancellation, preserves the source and any verified interpretation, and publishes neither a preliminary nor a late answer.

#### Scenario: Unidentified source at submission

- **WHEN** Buddy cannot identify the source notebook and page at the gesture or Submit, or cannot confirm the destination for that question
- **THEN** Buddy starts no provider request or further page write. Any page operation already submitted stays in the existing recovery process.
