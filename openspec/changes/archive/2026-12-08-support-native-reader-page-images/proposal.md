## Why

A portrait RM2 page saved at 1404 × 1872 currently fails to open in a Reader scenario. Resizing the file by hand discards handwriting detail before Reader can send it to a model.

## What Changes

Accept a portrait RM2 page image as a scenario input. Keep the 768 × 1024 overview used for navigation and selection, and take the three model detail strips from the full-size image.

## Capabilities

### Modified Capabilities

- `local-simulator` gains support for portrait RM2 scenario images.

## Impact

This affects the Reader simulator and its scenario documentation. Existing 768 × 1024 images keep their current behavior.
