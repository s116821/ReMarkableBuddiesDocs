## Context

The supervisor owns the editor session. The approved plugin starts through
Qt's application plugin interface. The firmware and companion differ from the
previous package although the service contracts are unchanged.

## Decisions

Choose the profile explicitly at package assembly. Verify the bundle, plugin,
profile, editor and companion together before switching sessions. Only the
supervised editor receives the plugin option and private plugin directory.
Restore the original services without those settings using the existing
recovery path. Use the installed Reader for capture, placement and response.

## Risks and rollback

A mismatched component must stop activation before handoff. A failure after
handoff uses the existing independent recovery service. Keep the previous
package available for rollback. Verify the screen and both original page
identities on hardware before calling this a working preview.
