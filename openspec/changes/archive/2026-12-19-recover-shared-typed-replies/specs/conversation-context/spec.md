## ADDED Requirements

### Requirement: Continue a shared conversation after a failed typed reply

When a submitted shared editor request fails at the provider or returns an invalid response, Buddy SHALL retain the exact typed question and a short failure reply together in the conversation if that question is still current. Buddy SHALL show the reply only on the verified question page.

#### Scenario: Ask again after a failure

- **WHEN** the model cannot answer a submitted follow-up and Buddy confirms the failure reply was saved on the same page
- **THEN** the user SHALL be able to submit another message in that conversation with the original source and earlier answers
- **AND** Buddy SHALL NOT send the failed request again, treat the failure message as model context or expose provider details

#### Scenario: A failure cannot claim a different request

- **WHEN** dispatch was refused, a new submission replaced the request, or an interruption ended the operation
- **THEN** Buddy SHALL NOT record a provider failure for that refusal, replacement or interruption
- **AND** a changed page or unconfirmed save SHALL NOT authorize a new edit from the old question
