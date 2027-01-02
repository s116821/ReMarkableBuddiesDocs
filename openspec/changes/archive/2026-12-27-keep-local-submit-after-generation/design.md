## Decision

Poll the existing question listener once after the Local typed Reader publishes its generated answer and before it claims a page write. Use the exact publication root to recheck the same question, binding and live visit. Commit a matching new Submit once, then use the existing clear confirmation and follow-up path. Keep the generated answer available as unconfirmed context and leave it off the page. A stale offer cannot clear a draft or authorize a page write. This check introduces no additional listener or wait.
