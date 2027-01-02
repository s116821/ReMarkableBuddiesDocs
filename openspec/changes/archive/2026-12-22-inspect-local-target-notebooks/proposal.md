# Inspect current local notebooks

## Why

An ordinary Reader notebook can record the source of a question. Buddy then
stores it as generation 6. The existing storage view rejects that generation,
so a user can lose the breakdown of disk use after asking a question.

## What changes

Extend the explicit notebook inspection command and both Manager hosts to
report ordinary generation 6 alongside generations 1 through 4. Keep shared
generations and replacement histories that require separate author validation
outside the supported set. Leave all maintenance and restore permissions alone.
