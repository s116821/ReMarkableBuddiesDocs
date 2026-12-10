## ADDED Requirements

### Requirement: Fresh shared Reader follow-up preserves unresolved delivery

An installed shared Reader SHALL accept a distinct, deliberately submitted handwritten question on the ordinary ink source when fresh native evidence and the current selected binding establish its adjacent Buddy page, and the earlier local output intent is the single exact active `OutputPending` for that binding. Reader SHALL retain the new source capture and open the already bound page before submitting the question to the model. It SHALL use the same conversation and create a distinct request and exchange. This admission SHALL apply only to Reader.

When the earlier exact answer is retained and its delivery is unresolved, Reader SHALL retain that answer once in the model's ordered conversation history, together with its recorded delivery state and applicable corrections. It SHALL keep the fresh question separate from that history. This admission SHALL leave the earlier answer and delivery evidence intact and SHALL NOT repeat its output, insert another page, or infer completion from navigation, a binding, or a stored response. The new gesture SHALL NOT carry forward the earlier reply's same-visit save observation. Any later settlement requires separately qualified evidence for the earlier output.

#### Scenario: Earlier answer text exists and delivery is unresolved

- **WHEN** the user releases a new handwritten question on the original ink source and the selected conversation has a positively observed adjacent Buddy page and an exact earlier reply with unresolved delivery
- **THEN** Reader opens that bound page before model submission and supplies the earlier reply exactly once as history with its unresolved delivery state and applicable corrections
- **AND** the new question belongs to a distinct exchange in the same conversation, while the prior reply remains unresolved

#### Scenario: A historical reply cannot qualify its destination

- **WHEN** an earlier insertion remains unconfirmed, the selected binding, chronology or pending output intent is conflicting or incomplete, or fresh observations do not establish the exact adjacent page
- **THEN** Reader retains the existing uncertainty and refuses this continuation without replaying or reinserting a page, starting a replacement conversation, or recording inferred completion
