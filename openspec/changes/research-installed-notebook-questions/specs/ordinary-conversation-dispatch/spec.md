## ADDED Requirements

### Requirement: Research for an installed Reader question on a captured page

An ordinary installed Reader with verified input scoped to the bound original page SHALL apply the saved research policy after admitting the handwritten question and its web intent. The ordinary non-destructive source-page submission SHALL use the single interpretation defined in reader-analysis, including Reader selection when Writer arbitration participates. Paths that use independent verification SHALL still require agreement. Reader SHALL retain the admitted wording, its historical page evidence, and eligible document and global subject memory without claiming indexed passages.

#### Scenario: Default research on a handwritten notebook question

- **WHEN** the applicable interpretation admits a question with no restriction, and the saved policy is Required
- **THEN** Reader SHALL use the existing qualified web provider under the captured request and source guards before composing a cited answer.
- **AND** an unavailable required provider, invalid result or changed source SHALL prevent an answer from being generated or written.

#### Scenario: A typed follow-up has been saved on a bound Buddy page

- **WHEN** the composer has independently saved a new typed turn in the bound conversation
- **THEN** Reader SHALL use the exact saved text as the new request in that conversation. Any original research source or answer attachment SHALL come from a retained capture matching the binding's original document and immediate-left page.
- **AND** an older conversation with no request source record SHALL reuse its retained, interpreted capture when it matches that binding. A blank-start conversation or one with no matching capture SHALL continue without an original-page attachment.

#### Scenario: A fresh handwritten question is on its original page

- **WHEN** Reader admits a new handwritten question from a verified capture of the original page
- **THEN** Reader SHALL use that fresh capture as the original source even when a Buddy page is already adjacent.

#### Scenario: A verified request skips internet research

- **WHEN** the applicable interpretation admits an explicit no-internet directive, or the saved policy is Disabled
- **THEN** Reader SHALL make no search call. Its answer may use the verified page image and eligible subject memory.
- **AND** an ambiguous or conflicting intent SHALL never authorize search.
