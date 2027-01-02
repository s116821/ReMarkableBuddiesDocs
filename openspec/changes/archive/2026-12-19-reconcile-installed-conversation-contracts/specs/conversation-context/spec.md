## ADDED Requirements

### Requirement: The default installed Reader source remains the bound original page

Ordinary installed Reader SHALL use the freshly admitted original page for a handwritten source question. A typed continuation SHALL use the exact new turn, eligible conversation history and only a retained original capture that matches the bound original document and immediate-left page. Without eligible original evidence it SHALL remain source-less.

#### Scenario: An unrelated media link or indexed original is present

- **WHEN** an ordinary page-scoped request has a mapped or archived PDF, EPUB or notebook, or prior turns link unrelated media
- **THEN** Reader uses the eligible bound original and chronological turn text without reading unrelated media or expanding the request to the full document. Explicitly admitted PDF and EPUB research paths retain their own acquisition rules.

#### Scenario: A typed continuation has no eligible original capture

- **WHEN** a blank conversation or a stale or unmatched original capture leaves no eligible bound source
- **THEN** Reader uses the new request and eligible history and memory without substituting an original page.

Source: [archived source and ordinary scope controls](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/workflow/resident_source/tests/shared_source_submission.rs#L1283) and [bound and blank Reader controls](https://github.com/s116821/ReMarkableBuddies/blob/b400233ea49d465e9668fdb3746ba3b1579c2c04/src/workflow/resident_source/tests/installed_reader_memory.rs#L220-L233).
