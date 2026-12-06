# Changelog

Each entry is one build of this starter. The rules it ships are shaped by numbered
decisions upstream; these are the ones that arrived since the previous build.

## 2026-12-06 16:20 UTC — source `499bfac`

No new decisions behind this build.

**2 file(s) changed since the previous build**, in:

- the project template — `global/templates/project/.gitignore`
- `settings.json` — `global/settings.json`

## 2026-12-06 15:48 UTC — source `13ca55c`

No new decisions behind this build.

**2 file(s) changed since the previous build**, in:

- the hooks — `hooks/claude-dashboard-state.sh`, `hooks/claude-plain-permission.sh`
- the scripts — `hooks/claude-dashboard-state.sh`, `hooks/claude-plain-permission.sh`

## 2026-11-21 20:57 UTC — source `90f2cb7`

No new decisions behind this build.

**2 file(s) changed since the previous build**, in:

- the slash commands — `global/commands/explain-permission-prompt.md`
- the scripts — `session-transcript.sh`
- documentation — `global/commands/explain-permission-prompt.md`

## 2026-11-21 03:16 UTC — source `278227a`

**2 new decision(s) behind this build:**

- **D61** — Sync Overleaf with `LATEX/` only, through Overleaf's git remote
- **D62** — Record the Claude models a session used in its log header, written by the script from the JSONL

**5 file(s) changed since the previous build**, in:

- **the working rules** — `global/CLAUDE.md`, the file you are invited to rewrite. A pull conflicts here if you have
- the hooks — `hooks/README.md`, `hooks/claude-plain-permission.sh`
- `settings.json` — `global/settings.json`
- the scripts — `hooks/claude-plain-permission.sh`, `session-transcript.sh`
- documentation — `hooks/README.md`

## 2026-10-20 17:20 UTC — source `0509250`

No new decisions behind this build.

**4 file(s) changed since the previous build**, in:

- the hooks — `hooks/README.md`, `hooks/claude-log-debt.sh`, `hooks/claude-usage-log.sh`
- the scripts — `check-prereqs.sh`, `hooks/claude-log-debt.sh`, `hooks/claude-usage-log.sh`
- documentation — `hooks/README.md`

## 2026-10-12 19:34 UTC — source `dfda027`

**3 new decision(s) behind this build:**

- **D58** — Decide the low-stakes kinds of ask; check the premise before acting
- **D59** — Commit and push without asking
- **D60** — Number LOG.md rows project-wide, with the session's number in parentheses

**5 file(s) changed since the previous build**, in:

- **the working rules** — `global/CLAUDE.md`, the file you are invited to rewrite. A pull conflicts here if you have
- the project template — `global/templates/project/LOG.md`
- the hooks — `hooks/claude-dashboard-state.sh`
- the scripts — `hooks/claude-dashboard-state.sh`, `renumber-log.sh`
- documentation — `CLAUDE.md`, `global/templates/project/LOG.md`

## 2026-09-08 21:20 UTC — source `9837149`

**1 new decision(s) behind this build:**

- **D57** — Name the thing; never point at it

**3 file(s) changed since the previous build**, in:

- **the working rules** — `global/CLAUDE.md`, the file you are invited to rewrite. A pull conflicts here if you have
- the slash commands — `global/commands/new-project.md`
- the project template — `global/templates/project/LOG.md`
- documentation — `global/commands/new-project.md`, `global/templates/project/LOG.md`

## 2026-09-08 20:37 UTC — source `3ef46fe`

**1 new decision(s) behind this build:**

- **D56** — A `LOG.md` key whose log is elsewhere gets a pointer, not a moved row

**4 file(s) changed since the previous build**, in:

- **the working rules** — `global/CLAUDE.md`, the file you are invited to rewrite. A pull conflicts here if you have
- the slash commands — `global/commands/audit-project.md`
- the scripts — `foreign-keys.sh`
- documentation — `CLAUDE.md`, `global/commands/audit-project.md`

## 2026-09-08 19:46 UTC — source `e435090`

**1 new decision(s) behind this build:**

- **D55** — A `LOG.md` session key is a link to its session log

**2 file(s) changed since the previous build**, in:

- **the working rules** — `global/CLAUDE.md`, the file you are invited to rewrite. A pull conflicts here if you have
- the slash commands — `global/commands/audit-project.md`
- documentation — `global/commands/audit-project.md`

## 2026-09-08 19:32 UTC — source `72112b5`

**7 new decision(s) behind this build:**

- **D48** — Render a session log's timestamps in the zone named by its own filename
- **D49** — An image-only prompt is a prompt
- **D50** — Report the finished thing, not the bugs met while making it
- **D51** — A background-notification turn is not a `P##`
- **D52** — A freshness check must fetch, or it must stay silent
- **D53** — A background event is an entry in its own right, not part of the entry above it
- **D54** — A repeated `D##` blocks the commit

**6 file(s) changed since the previous build**, in:

- **the working rules** — `global/CLAUDE.md`, the file you are invited to rewrite. A pull conflicts here if you have
- the slash commands — `global/commands/last.md`
- the hooks — `hooks/claude-decision-number-guard.sh`, `hooks/claude-repo-freshness.sh`
- `settings.json` — `global/settings.json`
- the scripts — `hooks/claude-decision-number-guard.sh`, `hooks/claude-repo-freshness.sh`, `session-transcript.sh`
- documentation — `global/commands/last.md`

## 2026-09-06 16:40 UTC — source `2cb5c50`

**1 new decision(s) behind this build:**

- **D47** — The starter's baseline is its last commit, and staleness is reported by `install.sh`

**1 file(s) changed since the previous build**, in:

- the scripts — `install.sh`

## 2026-09-06 16:28 UTC — source `a1415c9`

No new decisions behind this build.

**1 file(s) changed since the previous build**, in:

- the hooks — `hooks/claude-cwd-guard.sh`
- the scripts — `hooks/claude-cwd-guard.sh`

## 2026-09-06 16:27 UTC — source `03edff6`

**2 new decision(s) behind this build:**

- **D45** — A build product's `SESSIONS/` is never the log's home
- **D46** — `claude-switchboard` owns `claude-dashboard-state.sh`; this repo carries a checked copy

**4 file(s) changed since the previous build**, in:

- the hooks — `hooks/claude-dashboard-state.sh`
- `settings.json` — `global/settings.json`
- the scripts — `hooks/claude-dashboard-state.sh`, `install.sh`, `session-transcript.sh`

## 2026-08-19 05:16 UTC — source `f5984de`

No new decisions behind this build.

**1 file(s) changed since the previous build**, in:

- the scripts — `session-transcript.sh`

## 2026-08-19 01:37 UTC — source `dda2f1d`

No new decisions behind this build.

**1 file(s) changed since the previous build**, in:

- documentation — `README.md`

## 2026-08-19 01:37 UTC — source `71b1191`

No new decisions behind this build.

## 2026-08-19 01:33 UTC — source `2772f09`

No new decisions. Scripts or wording changed; the rules did not.

## 2026-08-18 17:02 UTC — source `9851f20`

No new decisions. Scripts or wording changed; the rules did not.

## 2026-08-18 16:57 UTC — source `d1e8c8f`

No new decisions. Scripts or wording changed; the rules did not.

## 2026-08-18 16:41 UTC — source `0cafc02`

No new decisions. Scripts or wording changed; the rules did not.

## 2026-08-18 02:35 UTC — source `171934e`

No new decisions. Scripts or wording changed; the rules did not.

## 2026-08-17 02:55 UTC — source `ef5fd34`

No new decisions. Scripts or wording changed; the rules did not.

## 2026-08-17 02:36 UTC — source `c358dbf`

**1 new decision(s) behind this build:**

- **D44** — Sandbox a trial install with `CLAUDE_CONFIG_DIR`, not a fake `HOME`

## 2026-08-15 19:57 UTC — source `ed76cfa`

First build. The rules arrive carrying **43 decisions** behind them (D1–D43).

Nothing to merge yet: this is where your copy starts.
