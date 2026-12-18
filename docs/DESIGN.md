# Design

What the code of prunus cannot say by itself: what it is for, the rules it keeps, how the main flows run, why things are
the way they are, and where it stops. The user-facing description is in `README.md`; client tools and their hook formats
are in `CLIENTS.md`.

## Purpose and scope

prunus is one shared knowledge store for AI coding sessions. Sessions on many machines and in several tools (Claude
Code, Gemini CLI, OpenCode, Qwen-Code) connect to a single server, which keeps curated insights as plain Markdown notes
and finds them again for later sessions.

It is a store of conclusions, not of transcripts. A session writes to it only when the user asks, with a summary the
session AI composed itself; what comes out of the summary is decided on the server by an LLM and the profiles of the
tree. It reads from it on every prompt, automatically, but only as pointers: the session AI gets note summaries and
fetches full notes itself over MCP.

Out of scope: any client-side storage beyond settings, per-user access control (there is one optional bearer token for
the whole server), and any search filtered by project.

The project is stalled: a later commit reverted a cleanup with the message "prunus is stalled; it stays as it was". No
plan for it is recorded in the notes repo.

## Terms

The names come from tree care, and the code uses them as job types and directory names.

- grove: the directory (`grove.path`) holding all trees.
- tree: one subdirectory of the grove, a named knowledge domain with its own notes and its own enabled profiles.
- note: one Markdown file in a tree, with frontmatter written by the server.
- profile: a Markdown file saying what a tree captures and skips, enabled per tree.
- grow: an LLM agent that integrates one chunk of new knowledge into a tree.
- shape: an LLM agent that reorganizes a whole tree, run after every N grows.
- heal: an LLM agent that propagates one note's change or deletion to related notes.
- prune: mechanical removal of a note from the index and of links to it from other notes.
- survey: mechanical indexing of one note: embed, upsert the record, resolve its wikilinks.

## Invariants

- The grove is the source of truth. The database (SQLite or PostgreSQL) is derived from it and can be rebuilt by
  surveying every note. The one other piece of state is `stats.json`, the per-tree grow counters, kept under
  `db.sqlite.path` whichever backend is in use.
- Everything reaches the index through the filesystem. Tools and agents write or delete note files; the watcher sees the
  change and queues the survey, heal or prune. A writer does not update the index itself. Grow, heal and shape also
  queue surveys and prunes for the paths their agents touched, which the watcher would queue anyway; jobs with the same
  key collapse while pending.
- Note paths are relative to their tree, lowercase kebab-case, and carry the `.md` extension. A tree is a direct
  subdirectory of the grove; directories starting with a dot are not trees, and `{tree}/.profiles/` is never scanned for
  notes.
- Every note in a tree is searchable. A note's `projects` list is recorded and returned with search results, but nothing
  filters by it.
- The search embedding is of the `summary` field only. A note without a summary is embedded from the first 500
  characters of its body.
- Frontmatter has exactly these fields: `id`, `summary`, `created`, `updated`, `projects`, `tags`. It is read and
  written by a small hand-made parser, so any other key in a file is lost the next time the server writes that note.
- Writes through `writeNote` are serialized per tree and path by an in-process lock. The lock does not cover other
  processes: an editor or Obsidian writing the same file is not coordinated with.
- Wikilinks are stored as links between note ids. A link whose target does not exist when its source is surveyed is not
  stored.
- A tree with no enabled profile extracts nothing: `update_notes` is accepted and then silently produces no chunks.
- Without `llm.chat.model`, capture, grow, heal and shape do nothing; indexing and search still work if an embed model
  is set.

## Flows

### Capture

1. The user runs `/prunus update [guidance]`. The session AI composes a summary document of resolved conclusions and
   decisions, without abandoned attempts, and calls `update_notes` with tree, project and document.
2. The tool returns "Document received." at once. `updateTree` runs detached from the request and is not queued.
3. `updateTree` loads the tree's combined profile and its list of note paths, and makes one chat call without tools. The
   model must answer with a JSON array of `{topic, excerpt}` chunks; the first `[...]` block in the reply is parsed and
   malformed output counts as no chunks. A failure here is logged and not retried.
4. Each chunk becomes a grow job. The grow agent gets the topic, the excerpt and every note's path and summary in the
   tree. It searches and reads notes and then writes, updates or deletes them, within 12 model steps, ending with
   `finish`.
5. After each grow the tree's counter is saved. Every `grove.shape.interval` grows (20 by default) a shape job runs over
   the whole tree, within 20 steps.

### Indexing

The watcher scans every tree at startup, queueing a survey per note, and then watches the grove recursively.

- A created or modified note queues a survey and a heal. A removed note queues a prune that also queues a heal.
- Survey hashes summary and body. If the hash and the embed model both match the stored record it stops; otherwise it
  embeds, upserts, and replaces the note's links with the wikilinks that resolve. A link target resolves by exact path,
  path without the extension, or file name in any directory of the tree. The hash does not cover tags or projects, so a
  change to only those is not re-indexed.
- Prune removes `- [[stem]]` entries from the "See also" section of every note that links to the pruned one, queues a
  survey for each, optionally queues a heal, and deletes the records.
- At startup, notes with no embedding or a different embed model than the configured one are queued for survey. This is
  how an embed model change gets applied.

### The queue

All jobs run in one in-process queue with two workers. A job is keyed by type, tree and path (or topic); queueing a job
with a pending key replaces the pending one. A failed job is retried up to five times, with waits of 5, 10, 20 and 40
seconds, and is then dropped with an error log. Nothing is persisted: jobs pending at shutdown are lost, except that the
startup scans queue surveys again. Lost grow jobs are not recovered.

### Context for a prompt

A client hook sends the prompt to `GET /tree/{tree}/context?query=...` and gets the top five notes as path and summary.
With an embed model set, the search is hybrid; if embedding fails or no embed model is set, it falls back to full-text
search only. The hook wraps the result in a tag and injects it as context, and exits silently, with no output, when
prunus is disabled, no tree is set, the query is empty, the server is unreachable (8 second timeout) or nothing matched.
A hook must never block or break the user's prompt.

The MCP tool `search_notes` runs the same search with the same fallback.

### Search

```
score = (embedding_distance × vector weight) + ((1 - fts rank) × fts weight)
```

A note is a candidate only if its cosine distance is below the vector gate. Full-text rank then adjusts the score of
candidates; it does not admit notes the gate rejected. Results sort by ascending score, so lower is more relevant. The
defaults are vector weight 0.6, fts weight 0.4 and gate 0.8. Full-text-only search is a fallback, not a second way in.

### Profiles

Profile definitions are Markdown files in the config directory (`cfg/profiles`). Only the `## Capture` and `## Skip`
sections count; other text is ignored. A tree enables a profile with a symlink `{tree}/.profiles/{name}.md` to the
definition, and the enabled profiles' sections are concatenated into one profile for the extraction prompt. A broken
symlink is logged and skipped. Profiles are managed through the MCP tools, so they are server-side state, not client
settings.

### Client settings

A hook reads `~/.prunus/settings.json` and every `.prunus/settings.json` from the working directory upward. For `tree`,
`enabled` and `project`, the nearest file that sets a key wins over the user file; `url` and `token` come only from the
user file. If the nearest project file sets `enabled: false`, the walk stops there. `project` defaults to the name of
the directory holding the nearest `.prunus/`. The `/prunus` command file describes the same rule in prose, because it is
carried out by the session AI and not by code, so the two must stay in step.

## Decisions

- Files first, database derived. Notes are plain Markdown in Obsidian-compatible trees, so they can be read, edited,
  versioned and synced without prunus, and the index can be thrown away. The cost is that every write has to be noticed
  by the watcher.
- Explicit capture. Knowledge enters at a moment the user chooses, as a document the session AI wrote from context it
  has, with abandoned attempts left out. The server LLM filters further through the tree's profiles.
- Context is pointers, not content. The per-prompt hook injects summaries and paths only, and the session AI reads full
  notes over MCP when it needs them. This is why the summary is the unit that is embedded and searched, and why a note's
  summary matters more than its body for being found.
- SQLite by default, PostgreSQL optional. SQLite needs nothing else installed: it downloads the `sqlite-vec` extension
  on first start and, if that fails, compares embeddings in JavaScript, which reads every embedding of the tree per
  query. PostgreSQL with pgvector is there for larger deployments. Both implement one store interface and no SQL appears
  outside the two backends.
- Hooks are Deno scripts for Claude Code, Gemini CLI and Qwen-Code, and a plugin for OpenCode. The reasons, the
  alternatives and the security tradeoffs are in `CLIENTS.md`, section "Architecture & Security".
- The MCP endpoint is stateless: each request builds a server and a transport, handles one message and closes them.
- Config is a TOML file selected by `PRUNUS_ENV`; with it unset the file is `settings.toml`, which is not tracked.
- Dependencies under `@meop/*` skip Deno's one-day minimum dependency age, because a release of the author's own package
  is needed by its dependents the same day.

Reasons that are not recorded anywhere: why profiles are symlinks rather than a per-tree list, and why embedding covers
only the summary. They are described above as they are.

## Limits

- A note deleted while the server is down leaves its database record behind. The startup scan only queues surveys for
  files that exist and never compares the database with the filesystem.
- A wikilink to a note that does not exist yet is not retroactively resolved when that note is created, unless the
  source is surveyed again.
- Pruning removes stale links only from the "See also" section. A wikilink inside the body stays in the file.
- Enabling or disabling a profile does not reprocess documents submitted earlier.
- An embed model change is picked up at startup only. Changing it while the server runs leaves old embeddings in place
  until the next start. Changing `llm.embed.dimension` on an existing database is not handled at all: the vector column
  keeps the dimension it was created with.
- With the SQLite vector extension, the nearest `limit × 3` embeddings are taken across all trees before the tree is
  filtered, so in a grove with several trees a search can return fewer results than exist.
- Every change under the grove, including the writes of grow, heal and shape agents, queues a survey and a heal. Nothing
  suppresses a heal on a note an earlier heal wrote, so the loop ends only when a heal finds nothing to change.
- The server starts listening before the store is initialized, so a request in the first moments of startup fails.
- Tree and path arguments of the MCP tools are joined onto the grove path without checking for `..`.
- With no `srv.auth.token`, the MCP and context endpoints are open. `/health`, `/` and `/cli/*` are never authenticated,
  and the token is kept in plain text in `~/.prunus/settings.json`. The server listens on all interfaces by default.
- Queue state is not persisted, as above.
- Some code is reachable from nothing: the store's `checkDuplicate`, the `search.dedup.threshold` setting,
  `getNoteEmbed`, and the "See also" helpers `getSeeAlsoLinks` and `addSeeAlsoLink`. Duplicate avoidance is left to the
  grow agent, which searches the tree before it writes.
