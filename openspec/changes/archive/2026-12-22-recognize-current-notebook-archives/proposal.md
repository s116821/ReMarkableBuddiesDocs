# Recognize current notebook archives

## Why

Buddy can write a complete format 6 notebook archive and return a successful
report. Manager currently treats that report as unconfirmed and rejects an
independent check of the same folder. A user may repeat an export that
already succeeded.

## What changes

Accept the two notebook formats in the existing browser and desktop controls.
Keep the original outcome of an interrupted export even if a later folder
check succeeds. Leave backup generation, restoration and storage inspection
unchanged.
