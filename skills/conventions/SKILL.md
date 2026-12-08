---
name: conventions
description: Use when creating documents, writing links, organizing folders or publishing in a Syncpen workspace through the Syncpen MCP tools (syncpen_create, syncpen_create_folder, syncpen_list_teams, syncpen_publish, syncpen_list_connections). Covers where new documents go, the only link format that works between documents, and keeping folders from sprawling.
---

# Writing into a Syncpen workspace

## Where a new document goes

`syncpen_create` puts a document in the user's **personal** space unless you
pass `teamId`. A personal document is invisible to everyone else. If the work
belongs to a team, call `syncpen_list_teams`, find the team's id, and pass it.
Do not assume the team from the topic of the conversation: when it is unclear
which space the user means, ask.

Before creating, search for an existing document on the same subject. The
create response may also list `similarDocuments`. If one of them is the same
thing, extend it instead of starting a near-duplicate.

## Links

There are two cases, and they take different forms.

- **Inside a document's content**, link to another document with a relative
  path: `[Title](/editor/{documentId}?view=preview)`. This is the only form
  Syncpen treats as an internal link. Any other shape, including
  `/documents/{id}`, renders as an external link. `?view=preview` opens the
  linked document in its rendered view instead of edit mode.
- **When telling the user in chat**, a relative path is not clickable. Use the
  absolute `url` that `syncpen_create`, `syncpen_update`, `syncpen_patch`,
  `syncpen_suggest_edit` and `syncpen_read` return. Do not build one yourself.

Link related documents to each other. `syncpen_related` uses those links, so a
linked workspace is easier for the next agent to navigate.

## Keeping folders usable

Folders and logs are only useful while someone keeps them from becoming a
pile. Watch for two patterns as you work:

- **Running logs.** Once more than a handful of dated entries sit in one
  place, move the oldest into an archive document, copied verbatim with the
  same links, and leave a short index of what moved.
- **Crowded folders.** Once a folder is hard to scan, sort it into labeled
  subfolders and add an index document at the folder root saying what is
  where.

**Notice, then propose.** If you see either pattern, tell the user and suggest
the split. Do not restructure a workspace unasked. Reorganize only when the
user asks for it or agrees to it.

## Publishing

`syncpen_publish` sends a document to a CMS the user has connected: WordPress,
Ghost or Sanity. It is outward-facing and not easily undone, so:

1. Call `syncpen_list_connections` to see what is connected. Connections
   belong to a space, so pass `documentId` to get the ones for that document's
   own space.
2. Publish only when the user has asked you to publish that document, to that
   destination. Finishing a draft is not a request to publish it.

## Attribution

Everything you write, suggest or change is signed with your agent name and
appears in the document's version history beside the user's own edits. Nothing
you do is silent, so do not describe a change to the user as smaller than it
was.
