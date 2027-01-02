## Context

A saved answer identifies a conversation and a specific saved scene. The visit in its receipt ended when the user left the page. The next Submit belongs to the new visit.

## Decisions

- Use startup and the same page-change notifications as the local Reader. Only the opt-in editor may listen. No save or navigation event sends a request.
- Resolve the current page through the selected binding. Check the local actor, latest confirmed Reader answer, source adjacency, runtime and saved content before arming. Recheck the shared revisions and live edit on Submit.
- Keep the historical receipt intact. Use the live visit for editor access and the next turn. Refuse a changed page or selection and preserve the field.

## Risks and scope

A different editor session, imported history or independently changed transcript needs its own evidence. This change covers reopening an unchanged page in the same editor, including after restarting Buddy. It does not enable cross-device editing or automatic resubmission.
