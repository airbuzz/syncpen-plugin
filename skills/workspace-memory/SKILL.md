---
name: workspace-memory
description: Use when the user wants work to carry over between conversations through Syncpen: "remember this", "log this session", "pick up where we left off", "what did we decide", "keep a record", a handoff to another agent or teammate, or a running log, decision record or index kept in the workspace. Covers catching up at the start of a session and writing the record at the end.
---

# Syncpen as memory between sessions

A conversation ends and its context is gone. A Syncpen document stays, and the
next session, the next agent or a teammate can read it. This skill is the loop
that makes that work: read the record first, write it back at the end.

## At the start: catch up

When the user asks to continue earlier work, or asks what was decided:

1. `syncpen_search` for the project or topic. Look for an index, a log or a
   decisions document before anything else.
2. `syncpen_recent_changes` with `since` set to the last session's date shows
   what changed in between, and whether a person or an agent changed it.
3. Read the single most relevant document. From there, `syncpen_related`
   lists what is usually worked on with it.

Then tell the user where things stand, in a few lines, before starting.

## At the end: write the record

When the user asks you to log, record or hand off the work, write it so
someone with none of this conversation's context can act on it.

A session entry has four parts:

- **What was done.** Concrete results, with links to the documents touched.
- **What was decided, and why.** The reason is the part people need later.
- **What is still open.** Questions, blockers, things not checked.
- **What comes next.** The first thing the next session should do.

Report honestly. If something was started and not finished, or built and not
tested, say so. A log that reads better than the work is worse than no log.

## Where the record goes

- If the workspace already has a log or an index for this project, use it.
  Add a dated section with `syncpen_patch`. Do not start a parallel one.
- If there is none, create one with `syncpen_create`, titled so it is easy to
  find again: "Project name: session log". Dated sections, newest at the
  bottom.
- Decisions that will be looked up again deserve their own document, linked
  from the log, so they are not buried in a dated entry.
- If the project has an index document, add a line for anything new you
  created. An index nobody updates stops being trusted.

## Keep it findable

Use the same titles and the same structure every time. The next session finds
the record by searching, so a predictable title is worth more than a clever
one. Link each new entry to the documents it mentions with
`[Title](/editor/{documentId}?view=preview)`.

## What not to store

Do not write secrets, passwords, API keys or tokens into a document. Do not
record private details about people that the user did not ask you to keep.
