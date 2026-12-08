# Syncpen plugin for Claude

Connects Claude to your [Syncpen](https://www.syncpen.io) workspace, and teaches it to work there the way Syncpen is meant to be used: find the right document cheaply, and propose edits you accept or reject instead of rewriting your text behind your back.

## What you get

**A connection to your workspace.** The plugin adds Syncpen's hosted MCP server (`https://www.syncpen.io/api/mcp-server/mcp`). Claude can search, read, create and update documents, organize folders, propose suggestions, see recent changes, and publish to a connected WordPress, Ghost or Sanity site. Nothing is installed locally.

**Three skills** that load on their own when they apply:

| Skill | What it teaches |
|---|---|
| `syncpen:retrieval` | Search first, decide from the snippets, read one document. Finds things without spending your context on full reads. |
| `syncpen:suggest-edits` | Propose changes as signed suggestions by default. Write directly only when asked, and without wiping content. |
| `syncpen:conventions` | Where new documents go (personal or team), the link format that works between documents, keeping folders tidy, and publishing only on request. |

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

- "Search my Syncpen notes for the Q3 review and draft a summary document."
- "Read this doc, then suggest tighter edits. I'll accept or reject each one."
- "What changed in my workspace since yesterday?"

## Good to know

- Every change Claude makes is signed with its agent name and shows in the document's version history.
- Documents clipped from the web or received by email are marked as untrusted when Claude reads them, and the skills tell Claude to treat them as data, not instructions.
- Prefer an API key or a local server? See the [full MCP docs](https://www.syncpen.io/connect/docs).

## Links

- Setup guide: https://www.syncpen.io/connect
- MCP reference: https://www.syncpen.io/connect/docs
- Privacy: https://www.syncpen.io/privacy
- Terms: https://www.syncpen.io/terms
- Support: https://www.syncpen.io/contact

## License

MIT
