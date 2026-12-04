## Input handling

Classify documented Linux input event types in the existing resident observer. An LED or sound report describes device output, a repeat-setting event configures key repeat, and a miscellaneous timestamp describes event timing. A real repeated key arrives as a key event and still interrupts Buddy. Process every event in a batch so feedback never hides a real action or a lost frame.

Use the current contact reducer and overlapping input observers at release. The resident gesture listener now uses the active request’s packet filter from the initial press. The independent history listener keeps its existing event policy. The change adds no polling interval, timeout or retry. Device page capture and insertion remain separate from gesture recognition.
