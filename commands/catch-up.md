---
description: See what changed in your Syncpen workspace and where things stand
argument-hint: "[since when, or a topic]"
---

Tell the user what has changed in their Syncpen workspace, following the `retrieval` and `workspace-memory` skills.

Scope: $ARGUMENTS

1. Call `syncpen_recent_changes`. If a time is given above ("since yesterday", "this week", a date), convert it to an ISO 8601 `since`. If a topic is given, `syncpen_search` for it and keep the changes to those documents. If nothing is given, show the most recent changes.
2. Group the result by document. For each: what changed, when, and whether a person or an agent did it (with the agent's name).
3. For the two or three most active documents, call `syncpen_list_suggestions` and say how many suggestions are waiting for the user.
4. Do not read documents in full unless the user asks. End with the one or two things that most need their attention.
