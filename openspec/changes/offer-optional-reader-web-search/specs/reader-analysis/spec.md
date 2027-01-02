## ADDED Requirements

### Requirement: Automatic web search is available to supported ordinary Reader answers

Installed ordinary Local and Shared Reader SHALL preserve the admitted source, conversation context and current question for handwritten and typed answers. With effective Automatic policy, no restriction on search for this question and a supported approved OpenAI model and endpoint, the final Reader-only answer request SHALL offer hosted `web_search` with automatic tool choice. It SHALL make no separate prelookup or fabricate research evidence. The provider may answer without searching. Recognition and Writer SHALL remain tool-free.

#### Scenario: An ordinary Reader question may need research

- **WHEN** an admitted ordinary handwritten or typed question takes a Reader-only answer path with Automatic policy, no restriction on search and verified OpenAI tool support
- **THEN** the final answer request offers web search and lets the model decide whether to use it, preserving the original model, guarded request and delivery checks.

#### Scenario: A progress update precedes the answer

- **WHEN** the answer request returns assistant commentary followed by a completed answer
- **THEN** Reader SHALL deliver only the answer and its own source links, whether or not the model searched.
- **AND** a progress update alone SHALL NOT count as an answer.

#### Scenario: The handwritten question is clear but permission to search is uncertain

- **WHEN** ordinary installed notebook recognition produces a complete, valid Reader question and selection with `request_web.intent` set to `unclear`
- **THEN** Automatic and Disabled SHALL answer the original question without an external lookup or an offered web tool, leaving the saved policy unchanged.
- **AND** Required SHALL refuse the uncertain instruction without sending a lookup or answer request. Invalid readings SHALL NOT become complete questions.

#### Scenario: A typed composer can route to Reader or Writer

- **WHEN** a mixed typed Reader/Writer composer sends its existing model route call
- **THEN** that call SHALL be tool-free. A direct answer completes without another request, and Writer routes remain tool-free.
- **AND** only the strict `reader-web` routing control may authorize one guarded Reader-only answer call with `web_search` set to auto, subject to current-question opt-outs, policy and tool support. The guarded call SHALL use the unchanged request context and original deadline.

#### Scenario: Search is off, unsupported or explicitly required

- **WHEN** the current question opts out, web is disabled, or Automatic lacks approved support
- **THEN** Reader omits web search from the answer request, with no arbitrary endpoint passthrough or model or provider substitution.
- **AND** an explicit Required policy without an opt-out retains the existing approved lookup and failure behavior.
