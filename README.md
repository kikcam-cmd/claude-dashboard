# Claude Dashboard

A cloud-accessible dashboard that surfaces every Claude Code project on my
machine in one place — what's in flight, what's blocked, what's left to do —
and lets me jump back into any project with one click.

## Goal

I work across many Claude Code projects (Personal, Creatify, MissAffiliate,
Scale House finance tool, etc.) and lose track of state between sessions.
This dashboard is the index: one screen, every project, current status,
remaining work, fast re-entry.

It must be reachable from anywhere — phone, laptop away from desk, browser
on another machine — not just my Mac.

## Core features

1. **Project buckets.** Each project (directory) renders as its own card,
   grouped by org (Personal / Creatify / MissAffiliate / Scale House).
2. **Per-project detail.** Clicking a card opens a detail view: recent
   activity, open todos, last Claude session summary, git status, blockers.
3. **Open in Claude.** A button on each card resumes a Claude Code session
   scoped to that project's directory on my Mac.
4. **Tasks remaining.** Each card shows a count and preview of outstanding
   work for that project.

## Architectural reality: this must be hybrid

The dashboard UI lives in the cloud (so I can hit it from anywhere), but
the data and the "open Claude here" action are inherently local:

- **Project list** lives at `~/Projects/<Org>/<project>` on my Mac.
- **Claude session transcripts** live at `~/.claude/projects/`.
- **Git status / TODOs / file scans** require filesystem access.
- **Opening Claude** requires launching a process locally.

So the system is two pieces:

### 1. Local agent (runs on my Mac)

A small daemon that:

- Watches `~/Projects/` and `~/.claude/projects/` for changes.
- Periodically scans each project for: git status, recent commits, todos
  (parsed from `CLAUDE.md`, `TODO`/`FIXME` comments, and Claude session
  transcripts), last-modified time, current branch.
- Pushes state to the cloud DB.
- Listens for "open project X" deep-link triggers from the cloud and
  launches a terminal running `claude` in that cwd.

### 2. Cloud dashboard (Next.js + Supabase)

- Reads project state from Supabase, renders the buckets and detail views.
- Auth-gated to me only.
- "Open in Claude" button → fires a signed trigger the local agent picks
  up (via Supabase realtime or a polled queue), which then opens the
  terminal session locally.

Stack mirrors the Scale House finance tool (Next.js + Supabase) so I can
reuse auth and deploy patterns.

## Sources of truth for "tasks remaining"

In priority order:

1. **Claude session todo state** — parsed from transcripts in
   `~/.claude/projects/<project-slug>/`, which contain `TodoWrite` entries.
2. **`CLAUDE.md` task sections** — if the file has a `## Tasks` or
   `## TODO` block, surface those.
3. **`TODO` / `FIXME` comments** — last-resort, lower-priority signal,
   shown as a count rather than a list.
4. **Open git changes** — uncommitted files as a "work in progress" hint.

## Open questions to resolve in planning

- Local agent: shell daemon (launchd) vs. Tauri tray app vs. a tiny Go
  binary? Tray app is the most user-visible but heaviest.
- "Open Claude" mechanism: custom URL scheme handler, or local HTTP
  endpoint the agent exposes? URL scheme is cleaner but Mac-specific.
- Auth model: single-user (just me) is simplest — Supabase row-level
  security keyed to my user, no team logic.
- How fresh does state need to be? Push-on-change vs. poll every N
  seconds — push is nicer but more code.
- Mobile experience: does the dashboard need to *do* anything from
  mobile, or just show state? "Open Claude" doesn't make sense on phone.

## Out of scope (v1)

- Multi-user / sharing.
- Editing project state from the dashboard (it's read-mostly, with the
  one exception of the "open" trigger).
- Replacing Claude Code's own session UI — this complements it.
