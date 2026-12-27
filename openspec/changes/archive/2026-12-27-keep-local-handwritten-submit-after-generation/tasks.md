## Implementation and acceptance

- [x] Check the existing Local handwritten question listener after answer publication and before page output.
- [x] Verify both Submit timings, one retained follow-up, one clear acknowledgment on the same editor connection, and the previous generated answer as unconfirmed context.
- [x] Review the existing stale-offer, provider-progress, failure and cancellation guards. The hosted workflow also covered follow-up save confirmation, failure feedback, and departure during typed answer settlement.
- [x] Sync and validate the conversation-context specification.
- [x] Confirm the paired Buddy hosted checks.
- [ ] Verify the sequence on an installed RM2.

## Evidence limits

Buddy #767 models the Submit queue with scripted editor input and provider replies. The queued case keeps “Four.” as a generated answer without display completion and supplies it to the next model request. The fixture controls when the queued offer becomes visible to Buddy. It does not exercise a physical Return press or establish timing on RM2.
