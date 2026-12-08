---
name: suggest-edits
description: Use when the user asks you to improve, tighten, review, proofread or rework text they wrote in an existing Syncpen document (syncpen_suggest_edit, syncpen_list_suggestions, syncpen_patch, syncpen_update). Covers proposing edits the user accepts or rejects one by one, and when a direct write is the right call instead. For new documents and added content, use the write skill.
---

# Editing text the user wrote

Writing new documents and adding content is direct: see the `write` skill.
This skill is for the other case, changing prose that is already there and
belongs to the user.

There are three ways to change a document. They differ in who decides.

| Tool | What it does | Who decides |
|---|---|---|
| `syncpen_suggest_edit` | Proposes a change. The document does not change until a person accepts it. | The user |
| `syncpen_patch` | Replaces one exact snippet, immediately. | You |
| `syncpen_update` | Replaces the whole document, immediately. | You |

## Suggest when the words are theirs

When the user asks you to improve, tighten, fix or rewrite part of something
they wrote, use `syncpen_suggest_edit`. Their text stays as it is, your change
appears beside it signed with your agent name, and they accept or reject each
one. That is the point of Syncpen: the person stays the editor.

Write directly, with `syncpen_patch` or `syncpen_update`, when the user has
asked for a specific change ("update the doc", "change the title to…", "add
this section", "replace the intro with this"), when you are adding new
content, or when the document is one you wrote or maintain for them, such as
a log, a draft you created or an index. Do not turn a plain request to write
into a round of suggestions.

If the request is to improve their own text and you cannot tell which they
want, suggest. A suggestion costs the user one
click. A direct edit they did not want costs them a trip through version
history.

## Making a suggestion

`syncpen_suggest_edit` takes:

- `documentId`
- `anchor`: `{ text }`, a snippet of the current document that occurs exactly
  once, or `{ from, to }` character offsets. Prefer `text`. Read the document
  first so the snippet is exact.
- `newText`: what replaces the anchored range.
- `note`: one line on why. The user sees it next to the suggestion, so make it
  useful: "cuts the repeated claim from the intro", not "improved clarity".

Keep each suggestion small and independent, one idea per suggestion, so the
user can accept some and reject others. Ten focused suggestions are better
than one that rewrites the page.

`syncpen_list_suggestions` shows what is still pending on a document. Check it
before adding more, so you do not propose the same change twice or pile new
suggestions onto text that already has one waiting.

Some documents are suggest-only. A direct write to one is refused. Use
`syncpen_suggest_edit` there.

## Writing directly, safely

**`syncpen_update` replaces the entire body. It is not a patch.** Whatever you
send as `content` becomes the whole document, and anything you leave out is
gone. Before calling it:

1. `syncpen_read` the document in the same turn. Do not work from memory or
   from an earlier read.
2. Make the change against that full text.
3. Send the complete result back, never just the section you touched.

**For a small change to a large document, use `syncpen_patch`.** It takes
`{ find, replace }`. `find` must match the current text exactly, whitespace
included, and must occur exactly once. If it is missing or ambiguous you get
an error saying which, and nothing changes.

Both accept `ifUnmodifiedSince`, the `updatedAt` from your last read. Pass it
and the write is refused if someone changed the document in the meantime.
Do this whenever the user might be editing at the same time.

## Afterwards

Every write and every suggestion returns a `url`. Give it to the user without
being asked, so they can open the document and see what you did.
