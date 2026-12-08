---
description: Write a new document in Syncpen on a topic
argument-hint: "<what to write>"
---

Write a new document in the user's Syncpen workspace, following the `write` skill.

What to write: $ARGUMENTS

1. If the request above is empty, ask what the document should be about and stop.
2. `syncpen_search` for existing documents on the topic. Use what is relevant as source material and link to it. If one already covers the same thing, tell the user and extend it instead.
3. Write the full document, finished text with no placeholders, and create it with `syncpen_create`.
4. Reply with a short description of what you wrote and the `url`.
