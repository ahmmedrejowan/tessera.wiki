# Architecture

For anyone reading the code. `AGENTS.md` in the repository is the short version; this is the
reasoning.

## Three processes, one contract

```
src/
├── main/      Everything that touches the disk, the network or another program
├── preload/   The only bridge: window.tessera
├── renderer/  The window. It never touches a file itself
└── shared/    What both sides agree on, including the contract
```

The window asks; the main process answers. Nothing in the renderer opens a file, spawns a program
or reaches the network: it calls a channel in `src/shared/ipc.ts`, and exactly one handler in
`src/main/ipc/` answers it.

`src/main/index.ts` is a composition root and nothing else: it builds the services once and hands
each group of handlers the part of the app it needs. A handler cannot reach for anything it was
not given. A test reads the contract and the handlers and fails if a channel is missing, answered
twice, or answered without being declared.

## The main process

| Folder | What it owns |
|---|---|
| `ipc/` | One file per area: the app, libraries, packs, collections, games, things coming in, agents, keeping safe |
| `library/` | The library on disk: the layout, packs, collections, the bin, names |
| `index/` | The SQLite index: listing files, classifying them, queries, facets, search |
| `import/` | Planning an import and running it |
| `downloads/` | The queue, and the sites whose pages it can read |
| `projects/` | Games: engines, copying in, credits, dependencies between files |
| `backup/` | Kopia, rclone, storage targets, passwords, the recovery kit |
| `sync/` | Syncthing |
| `mcp/` | The agent door: the server, the tools, the skill file, the call history |
| `thumbs/` | Previews, drawn in a hidden window |

## The index

One SQLite database per library, in Tessera's data folder. It mirrors the library: packs, assets,
the words they can be searched by (FTS5), and which collection holds what.

It is a cache, deliberately. `SCHEMA_VERSION` in `index/db.ts` is bumped whenever the shape
changes, which drops every table and reads the library again. Nothing is lost by that, because
nothing lives there that is not in the folders.

## The window

React with MUI, themed from a single seed colour through Material 3 tokens, so light and dark are
generated rather than hand-written. Zustand holds what the window remembers (selection, filters,
where you are); TanStack Query holds what it asked the app for, keyed by the index version, so one
`index:changed` event refreshes everything that is showing library data.

## The agent door

`mcp/` runs an HTTP server bound to 127.0.0.1 while the app is open. Every tool is declared once,
in `mcp/tools/`, a file per group; the server offers them, the tools page lists them, the skill
file is written from them, and the history names them. Tools are gated by group, and the two
groups that reach past the library or cannot be undone start switched off.

## Rules the code follows

- **Plain English everywhere a person can see it.** Labels, errors and help are written for
  someone who is not a programmer.
- **Comments say why, not what.**
- **Nothing loses files.** Deleting means the bin; writes that could half-finish are atomic.
- **Four runtime dependencies.** Everything else is a dev dependency.
