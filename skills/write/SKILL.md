---
name: write
description: Use whenever the user wants something written, drafted, saved, noted, logged or kept in Syncpen: a new document, notes from this conversation, a report, a plan, a spec, a summary, meeting notes, a draft article, or more content added to a document that already exists. Covers creating documents with syncpen_create, filling and extending them with syncpen_update and syncpen_patch, placing them in a folder or team space, and handing the link back.
---

# Writing in a Syncpen workspace

Syncpen is a workspace an agent can write in. When the user asks you to write,
draft, save or note something there, do it: create the document, write the
whole thing, and give them the link. Do not answer with the text in chat and
an offer to save it later, and do not ask permission for a write the user just
requested.

## Write a new document

1. **Check it does not already exist.** One `syncpen_search` on the subject.
   If a document on the same thing is there, extend it (see below) instead of
   starting a second one.
2. **Decide where it goes.** `syncpen_create` writes to the user's personal
   space unless you pass `teamId`. If the work is for a team, get the id from
   `syncpen_list_teams`. Pass `folderId` to file a personal document in a
   folder. `syncpen_list_folders` shows what exists; `syncpen_create_folder`
   makes a new one when nothing fits.
3. **Create it complete.** Call `syncpen_create` with a `title` and the full
   markdown `content` in one call. Do not create an empty shell and fill it in
   afterwards unless the document is too long to send at once.
4. **Hand over the link.** The response has a `url`. Give it to the user.

## What a good document looks like

- A specific title that will still make sense in a list six months from now:
  "Q3 pricing review: decisions", not "Notes".
- Open with one or two lines saying what the document is and when it was
  written. Then `##` sections.
- Plain markdown: headings, lists, tables, code blocks, links, block quotes.
- Write the finished text. No placeholders, no "TODO: expand", no summary of
  what you would write.
- Link to related documents in the workspace with
  `[Title](/editor/{documentId}?view=preview)`.

## Add to a document that exists

Pick the tool by the size of the change.

- **Add or change one part:** `syncpen_patch` with `{ find, replace }`. To
  append a section, `find` the last line of the document and `replace` it with
  that same line followed by the new section. `find` must match exactly and
  occur once.
- **Rewrite most of it:** `syncpen_read` first, in the same turn, then
  `syncpen_update` with the complete new body. `syncpen_update` replaces
  everything: whatever you leave out is deleted.
- **Rename or move it:** `syncpen_update` with only `title`, `folderId` or
  `teamId`. Leave `content` out and the body is untouched.

Pass `ifUnmodifiedSince` (the `updatedAt` from your read) on content writes, so
you do not overwrite an edit the user made in the meantime.

## Long documents

If a document is too long for one call, create it with the opening sections,
then append the rest section by section with `syncpen_patch`. Tell the user it
is being written in parts, and give the link once the last part is in.

## Saving what happened in a conversation

When the user says "save this", "put this in Syncpen" or "note that down",
they mean the substance, not the transcript. Write the result: the decision
and its reasons, the final version of the text, the plan as agreed, the facts
found and where they came from. Leave out the back-and-forth that led there.

## When to hold back

Direct writing is the default for new documents and for documents you keep for
the user. One case differs: changing prose the user wrote themselves, when
they asked for improvements and not for a specific change. There, propose the
edits as suggestions they accept or reject. The `suggest-edits` skill covers
that.

Some documents are marked suggest-only and refuse a direct write. Use
`syncpen_suggest_edit` on those.

## Afterwards

Say what you wrote and where, in one or two lines, with the `url`. Everything
you write is signed with your agent name in the document's version history.
