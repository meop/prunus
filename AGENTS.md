# AGENTS.md

prunus is a shared knowledge store for AI coding sessions, served over MCP and HTTP by a Deno server. The README is for
users. `docs/DESIGN.md` holds the design: invariants, flows, decisions, limits. `docs/CLIENTS.md` holds the per-tool
client details (hook events, install, settings file locations).

Read `docs/DESIGN.md` before changing the queue and its jobs, indexing, search, profiles, client settings resolution, or
anything that writes notes. Read `docs/CLIENTS.md` before changing `src/cli/`.

The code uses a tree-care vocabulary: a grove holds trees, a tree is a directory of notes, and the job types are survey,
grow, heal, prune and shape. `docs/DESIGN.md`, section "Terms", defines each.

## Commands

```bash
deno task format          # apply formatting (modifies files)
deno task format:check    # verify formatting without modifying
deno task lint
deno task check           # type check
deno task test
deno task start           # development mode with hot reload
deno task start:systemd   # install and start the user service
deno task stop:systemd
```

After every change run them in this order: `format`, `lint` (fix what it finds and go back to `format`), `check`,
`test`. Markdown is formatted with `deno fmt` and checked with `deno fmt --check`.

- `check` type-checks only `src/srv.ts` and what it imports. `src/cli/` (installer, hooks, plugin) is not covered; check
  those files with `deno check` by path.
- The server reads `settings.toml` at import time, so anything importing `src/stng.ts` fails without it. It is not
  tracked: copy `settings-dev.toml` to it. A new worktree has none.
- `test` sets `PRUNUS_ENV=test`, which reads the tracked `settings-test.toml`. That file points the database and grove
  at the same paths as `settings-dev.toml`, so tests must stay on pure functions and never touch a store or a grove.

## Conventions

- Deno only: Deno APIs, JSR or `npm:` imports, no `node_modules`. The OpenCode plugin is the one file that runs in
  another runtime, OpenCode's own.
- `if` bodies always take braces, with the body on the next line.
- Imports are in two groups, external packages then local files, one blank line between; within a group, alphabetical,
  except that `stng.ts` comes first among the local ones.
- Note paths are tree-relative everywhere. Build absolute ones from `grove.path`, the tree and the path, and prefer the
  reader and writer under `src/tree/` for note files.
- Comments follow the global rule.

## Where the code misleads

- `projects` is stored, indexed and returned by search, and a PostgreSQL index exists on it, but nothing filters by it.
  Search is deliberately per tree, over all notes.
- `search.dedup.threshold`, the store's `checkDuplicate` and `getNoteEmbed`, and the "See also" `get` and `add` helpers
  are never called. Deduplication happens in the grow agent, not in the store.
- A hybrid search needs the vector gate to pass. Full-text-only search is a fallback when embedding fails, not an
  alternative way for a note to match.
- Writers do not index. MCP note tools and agents change files, and the watcher queues the survey, heal and prune. Do
  not call the store from a tool to "keep the index in step".
- `update_notes` returns before any work is done; its processing is not in the queue and is not retried.
- The grow counters in `stats.json` live under `db.sqlite.path`, also with PostgreSQL.
- Only the `## Capture` and `## Skip` sections of a profile file are read. Enabling a profile is a symlink under
  `{tree}/.profiles/`.
- Frontmatter is parsed by hand and knows six fields; any other key is dropped when the server rewrites the note.
- `src/cli/prunus.md` states the client settings rule in prose for the session AI to follow. Keep it in step with
  `loadSettings` in `src/cli/hooks/mod.ts`.

## Publishing

Releases follow the `git` skill: the version bump goes in the commit with the change, CI tags and publishes a version
that has no tag yet, a stable version from `main` and a pre-release version only from its `rc-<version>` branch.

The repo has no version to bump except the MCP server's `version` in `src/mcp/server.ts`, and no CI workflow. Nothing is
published as a package. Clients install from a running server's `/cli/install`, which serves the files under `src/cli/`
as they are on that server.
