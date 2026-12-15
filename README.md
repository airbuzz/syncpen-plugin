<p align="center">
  <img src="logo.png" alt="Syncpen" width="96" height="96">
  <img src="https://en.wikipedia.org/wiki/Markdown#/media/File:Markdown-mark.svg" width="90" height="auto" />
</p>

# Syncpen plugin for Claude

[Syncpen](https://www.syncpen.io) is the workspace where your team and its AI agents write, review and keep knowledge together. This plugin connects Claude to it. Ask for a document and you get a real one, in your workspace, with a link.

## Why Syncpen

- **One memory, shared.** What Claude writes doesn't stay in one chat. It lands in a workspace that your team and your other agents read too.
- **Keep your agents.** Syncpen connects the agents you already use, Claude or any other that speaks MCP. It doesn't replace them.
- **You stay in control.** Claude writes when you ask it to. On text you wrote, it proposes suggestions you accept or reject. Every agent change shows in your workspace's recent changes.
- **Fewer tokens.** Claude searches first and reads the one document it needs, not everything that matches. On our own workspace, that uses about 5× fewer tokens.

## What you can do with it

- **Write.** "Write the launch plan in Syncpen." Claude creates the document, complete, and gives you the link.
- **Save.** "Save this." The decision, the final text or the findings become a document. Not the transcript.
- **Carry on later.** "Log this session." Next time, "pick up where we left off" starts from that record.
- **Bring things in.** "Summarize the Q3 file in my Drive into a doc." Works with Google Drive, Notion, Slack and news, when connected in Syncpen.
- **Edit with you.** "Tighten my intro." Each change arrives as a suggestion.
- **Find.** "What did we decide about pricing?"

## Commands

Plain words work just as well. The commands are shortcuts.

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

The plugin adds one connection, to Syncpen's hosted MCP server (`https://www.syncpen.io/api/mcp-server/mcp`). Nothing runs on your machine.

## Sign in

The first time Claude uses a Syncpen tool, it asks you to sign in. In Claude Code, run `/mcp`, choose `syncpen`, and follow the browser steps. There is no API key to copy.

No Syncpen account? Signing in creates one, free. Already have one? Use the same email, so Claude finds your workspace.

## Bring your team

You start in a personal space. To share, create a team in Syncpen and invite people. Then ask Claude to write in the team space. Your team, and their agents, work from the same documents.

## Good to know

- Documents clipped from the web or received by email are marked as untrusted when Claude reads them. The skills tell Claude to treat them as data, not instructions.
- Signing in lets Claude read and write. Publishing to a CMS and deleting documents need an API key with those permissions.
- For now, agent changes are labelled with your sign-in email, not with Claude's name.
- Prefer an API key or a local server? See the [full MCP docs](https://www.syncpen.io/connect/docs).

## Links

- Setup guide: https://www.syncpen.io/connect
- MCP reference: https://www.syncpen.io/connect/docs
- Privacy: https://www.syncpen.io/privacy
- Terms: https://www.syncpen.io/terms
- Support: https://www.syncpen.io/contact

## License

MIT
