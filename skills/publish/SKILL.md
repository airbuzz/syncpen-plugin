---
name: publish
description: Use when the user asks to publish a Syncpen document to their website or blog, or to send it to WordPress, Ghost or Sanity (syncpen_publish, syncpen_list_connections). Covers finding the right connection, publishing as a draft or live, and what to do when the connection is not allowed to publish.
---

# Publishing a Syncpen document

`syncpen_publish` sends a document to a CMS the user has connected to
Syncpen: WordPress, Ghost or Sanity. It puts the user's words in front of
other people, so it happens only when they asked for it.

## Before publishing

1. **The user asked to publish this document, to this place.** Finishing a
   draft is not a request to publish it. If they said "publish it" and more
   than one site is connected, ask which.
2. **Find the connection.** Call `syncpen_list_connections` with the
   `documentId`. Connections belong to a space, and this returns the ones for
   the document's own space. If nothing is connected, tell the user it is set
   up in Syncpen's settings.
3. **Read the document once** if you have not in this conversation, so you
   know what is about to go out. Mention anything that looks unfinished:
   placeholders, empty sections, notes to self.

## Publishing

`syncpen_publish` takes:

- `documentId`
- `target`: `wordpress`, `ghost` or `sanity`
- `connectionId`: which connection, when the space has more than one for that
  target
- `status`: **always pass it.** Left out, the document goes live. Pass
  `draft` unless the user said to publish live. The live value is `publish`
  for WordPress and `published` for Ghost and Sanity. A draft on their site
  can be checked and published in one click. A live post cannot be taken back
  quietly.
- `postType`: `post` or `page`
- `title`: only to publish under a different title than the document's

Afterwards, tell the user where it went and in what state, with the link the
tool returns.

## If publishing is refused

Publishing needs the `publish` permission on the connection between the AI
client and Syncpen, and not every connection has it. A connection signed in
through the browser can read and write documents but may be refused here. If
`syncpen_publish` answers that the `publish` scope is missing:

- Do not retry and do not look for another route.
- Tell the user the document is ready in Syncpen and can be published from
  the app, or that they can connect with an API key that has the publish
  permission (Syncpen → Settings → API Keys). Setup is at
  https://www.syncpen.io/connect/docs.
