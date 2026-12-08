# Syncpen plugin for Claude

Lets Claude write in your [Syncpen](https://www.syncpen.io) workspace. Ask it to draft a document, save what a conversation produced, or keep a running log, and the result is a real document in your workspace with a link, signed with Claude's name in the version history.

## What you can do with it

- **Write.** "Write the launch plan in Syncpen." Claude creates the document, complete, and gives you the link.
- **Save.** "Save this." The decision, the final text or the findings from the conversation become a document. Not the transcript.
- **Carry on later.** "Log this session." Next time, "pick up where we left off" starts from that record.
- **Bring things in.** "Summarize the Q3 file in my Drive into a doc." Works with Google Drive, Notion, Slack and news, when connected in Syncpen.
- **Edit with you.** "Tighten my intro." Claude proposes each change as a suggestion you accept or reject.
- **Find.** "What did we decide about pricing?" Claude searches first and reads one document, not ten.

## Commands

| Command | What it does |
|---|---|
| `/syncpen:save [what]` | Saves what the conversation produced as a document. |
| `/syncpen:draft <topic>` | Writes a new document on a topic, using what is already in your workspace. |
| `/syncpen:log [project]` | Adds a session entry to the project's log: done, decided, open, next. |
| `/syncpen:catch-up [since]` | Shows what changed, who changed it, and what is waiting for you. |
| `/syncpen:find <query>` | Finds a document or an answer in your workspace. |

## Skills

These load on their own when they apply. You do not call them.

| Skill | What it teaches Claude |
|---|---|
| `write` | Create documents complete, extend existing ones without wiping them, file them in the right place, hand back the link. |
| `workspace-memory` | Read the record at the start of a session, write it back at the end, keep it findable. |
| `sources` | Read from connected Drive, Notion, Slack and news, and write a document that says where things came from. |
| `suggest-edits` | When the words are yours, propose changes as suggestions you accept or reject. |
| `retrieval` | Search first, decide from the snippets, read one document. |
| `conventions` | Personal and team spaces, links between documents, keeping folders tidy. |
| `publish` | Send a document to WordPress, Ghost or Sanity, as a draft unless you say otherwise. |

## The connection

The plugin adds Syncpen's hosted MCP server (`https://www.syncpen.io/api/mcp-server/mcp`). Nothing is installed locally.

## Install

In Claude Code:

```
/plugin install syncpen --marketplace airbuzz/syncpen-plugin
```

Or from your shell:

```
claude plugin marketplace add airbuzz/syncpen-plugin
claude plugin install syncpen@syncpen
```

## Sign in

You need a Syncpen account. It is free to start at [syncpen.io](https://www.syncpen.io).

The first time Claude uses a Syncpen tool, it asks you to sign in. In Claude Code, run `/mcp`, choose `syncpen`, and follow the browser steps. Sign in with the same email as your Syncpen account: that is how the connection finds your workspace. There is no API key to copy.

## Try it

- "Write a one-page brief on our onboarding flow in Syncpen."
- `/syncpen:save` at the end of a working session.
- "Read my draft and suggest tighter edits. I'll accept or reject each one."
- `/syncpen:catch-up since yesterday`

## Good to know

- Every change Claude makes is signed with its agent name and shows in the document's version history.
- Documents clipped from the web or received by email are marked as untrusted when Claude reads them, and the skills tell Claude to treat them as data, not instructions.
- Signing in through the browser lets Claude read and write. Publishing to a CMS and deleting documents need an API key with those permissions.
- Prefer an API key or a local server? See the [full MCP docs](https://www.syncpen.io/connect/docs).

## Links

- Setup guide: https://www.syncpen.io/connect
- MCP reference: https://www.syncpen.io/connect/docs
- Privacy: https://www.syncpen.io/privacy
- Terms: https://www.syncpen.io/terms
- Support: https://www.syncpen.io/contact

## License

MIT
