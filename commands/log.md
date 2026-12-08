---
description: Log this session to Syncpen so the next one can pick up from it
argument-hint: "[project or log name]"
---

Write a record of this session to the user's Syncpen workspace, following the `workspace-memory` skill.

Project or log: $ARGUMENTS

1. `syncpen_search` for an existing log or index for this project. If one exists, add a dated section to it with `syncpen_patch`. If none exists, create "<project>: session log" with `syncpen_create`.
2. The entry has four parts: what was done (with links to documents touched), what was decided and why, what is still open, and what comes next.
3. Be exact about state. Anything unfinished, untested or unverified is reported as such.
4. Reply with the `url` and the "what comes next" line.
