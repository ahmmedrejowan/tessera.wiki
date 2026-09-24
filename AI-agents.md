# AI agents

![AI agents](https://raw.githubusercontent.com/ahmmedrejowan/tessera/main/docs/images/10-agents-settings.png)

While Tessera is open it answers AI agents on your own computer, over MCP (the Model Context
Protocol). An agent working beside you can then use the library: search it, record a licence,
gather a collection, link assets into a game, bring new packs in.

## Connecting one

![Connecting](https://raw.githubusercontent.com/ahmmedrejowan/tessera/main/docs/images/11-agents.png)

Home, AI agents, has the address and a block Tessera can write into your agent's settings for you:
Claude Code, Claude Desktop, Cursor, VS Code and Windsurf each have a **Set it up** button, which
reads the file, adds Tessera's entry, and keeps a copy of the old file beside it.

Anything else takes the same JSON:

```json
{ "mcpServers": { "tessera": { "type": "http", "url": "http://127.0.0.1:7458/mcp" } } }
```

An agent that can only speak stdio needs a bridge: `npx mcp-remote http://127.0.0.1:7458/mcp`.

## The skill file

A page of Markdown that teaches an agent how this place works: the words Tessera uses (pack, asset,
collection, linking, Review, the bin) and the rules that matter, first among them **never guess a
licence**. Install it for Claude Code in one press, save it anywhere, or copy it into a project.

## What agents may do

49 tools, in groups, each with a switch:

| Group | What it covers | As it comes |
|---|---|---|
| Looking | search, packs, files, collections, games, activity | on |
| Filing | stars, collections, licences, tags, archive, Review | on |
| Linking to a game | setting a game up, copying in, taking out | on |
| Bringing things in | files from this computer, links, downloads | on |
| Deleting to the bin | delete and restore | on |
| The app itself | libraries, settings, reindex, backup | **off** |
| Deleting for good | emptying the bin, discarding a Review pack | **off** |

The last two are marked in red in the app. Every tool says what it takes, what it gives back, and
shows an example answer.

## What it cannot do

- **Delete anything for good**, unless you turn that group on. Deleting means the bin.
- **Be reached from anywhere else.** The address is bound to this computer, and a web page cannot
  use it either: requests carrying another site's origin, or another name for this machine, are
  refused.
- **Work quietly.** Every call is listed under Recent calls on Home, with what was asked and
  whether it worked, and every change is written into Activity as an agent's doing.

## The port

7458 by default. If something else has it, Tessera says which program, and offers to take the next
free port or to stop that program.
