---
description: Save what this conversation produced as a Syncpen document
argument-hint: "[title or what to save]"
---

Save the result of this conversation to the user's Syncpen workspace, following the `write` skill.

What to save: $ARGUMENTS

If nothing is given above, save the most recent substantial thing produced in this conversation: the final text, the plan as agreed, the decision and its reasons, or the findings and their sources. Save the substance, not the transcript.

1. `syncpen_search` once to see whether a document on this already exists. If it does, add to it instead of creating a second one.
2. Otherwise `syncpen_create` with a specific title and the complete markdown content.
3. Reply with one or two lines saying what was saved, and the `url` from the response.

When the user has asked to save, do it without asking for confirmation first. Do not save anything the user did not ask to have saved.
