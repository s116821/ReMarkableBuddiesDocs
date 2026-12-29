## ADDED Requirements

### Requirement: Automatic web search is available to supported ordinary Reader answers

Installed ordinary Local and Shared Reader SHALL preserve the admitted source, conversation context and current question for handwritten and typed answers. With effective Automatic policy and a supported approved OpenAI model and endpoint, the final answer request SHALL offer hosted `web_search` with automatic tool choice. It SHALL make no separate prelookup or fabricate research evidence. The provider may answer without searching. Recognition and Writer SHALL remain tool-free.

#### Scenario: An ordinary Reader question may need research

- **WHEN** an admitted ordinary handwritten or typed Reader question has Automatic policy and verified OpenAI tool support
- **THEN** the final answer request offers web search and lets the model decide whether to use it, preserving the original model, guarded request and delivery checks.

#### Scenario: Search is off, unsupported or explicitly required

- **WHEN** the current question opts out, web is disabled, or Automatic lacks approved support
- **THEN** Reader omits web search from the answer request, with no arbitrary endpoint passthrough or model or provider substitution.
- **AND** an explicit Required policy without an opt-out retains the existing approved lookup and failure behavior.
