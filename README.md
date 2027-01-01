# claude-setup

Personal Claude Code configuration, kept here so it can be restored on any machine. [Dev Workflow](skills/dev-workflow/SKILL.md) and [Deep Planning](skills/deep-planning/SKILL.md) also work together in Codex.

## What's in here

### Skills (`~/.claude/skills/`)

- [Dev Workflow](skills/dev-workflow/SKILL.md) (`/dev-workflow`) coordinates feature development and research, reviews repository structure, and maintains a labbook and its index. For each PR it checks the root and affected module READMEs and records what changed or why no edit was needed.
- [Deep Planning](skills/deep-planning/SKILL.md) (`/deep-planning`) clarifies design decisions before implementation. Dev Workflow calls it for new features. You can also request it directly.
- `skills/writing-experiment-reports/` — writes up a finished experiment or analysis as a report that follows the order you actually worked, in chat, markdown or HTML. `template.html` is the starter for HTML reports.
- `skills/use-opus-4-6/` — Claude does the thinking, then an Opus 4.6 subagent rewrites the final report for readability. Needs `agents/opus-4-6-writer.md`.

### Subagents (`~/.claude/agents/`)

- `agents/fable-specialist.md` — Fable subagent for hard reasoning: substantial implementation, architecture, complex debugging, code audits, scientific analysis. The delegation policy in `CLAUDE-csf.md` and `CLAUDE-isam.md` sends work here.
- `agents/opus-4-6-writer.md` — rewriter subagent pinned to `claude-opus-4-6`, used by `use-opus-4-6`

### Settings and CLAUDE.md templates

- `claude/settings.json` — template of `~/.claude/settings.json` (plugin list, model, permissions, UI prefs)
- `CLAUDE-mac.md` — project `CLAUDE.md` template used on the Mac (documentation standards, lab notebook protocol, general working rules)
- `CLAUDE-csf.md` — `CLAUDE.md` template used on CSF3 (UV environment, which model to delegate which work to, fable-specialist delegation policy)
- `CLAUDE-isam.md` — `CLAUDE.md` template used on Isambard; same structure as `CLAUDE-csf.md`

### Scripts

- `scripts/gpu-reserve.sh` — Slurm job that holds one GPU for 24 hours and resubmits itself after a delay (default `14h`, or pass one as the first argument), so a reservation is always queued. The resubmit path inside is hard-coded to the Isambard home directory (`/home/u6tn/han00.u6tn/gpu-reserve.sh`).
- `scripts/gpu-status.sh` — shows whether a `gpu-reserve` job is running, on which node, and the `srun` command to open a shell on it

## What's deliberately NOT in here

- `.credentials.json`, OAuth tokens, MCP secrets — never commit these
- `history.jsonl`, `session-env/`, `tasks/`, `projects/*/memory/` — per-machine session state and auto-memory, not portable
- The `herdr-agent-state.sh` hook — installed/managed by the third-party `herdr` integration; reinstall it on the new machine via herdr itself instead of copying the file
- Plugin source code (e.g. `superpowers`, `code-simplifier`) — these live in their own repos and are installed via Claude Code's plugin marketplace system, not copied here

## Restoring on a new machine

### 1. Skills and subagents

```bash
mkdir -p ~/.claude/skills ~/.claude/agents
cp -r skills/* ~/.claude/skills/
cp agents/*.md ~/.claude/agents/
```

`use-opus-4-6` needs `opus-4-6-writer`. The CSF3 and Isambard project templates use `fable-specialist`.

#### Install just the development workflow

Run the following from the repository root in Bash. Choose one destination. The commands copy both skills, including the Codex UI metadata in `skills/dev-workflow/agents/openai.yaml`. Back up local edits before replacing an existing copy.

```bash
dest="$HOME/.claude/skills"
# For Codex, use this destination instead
# dest="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$dest"
cp -R skills/dev-workflow skills/deep-planning "$dest/"
```

Try `/dev-workflow` in Claude Code or `$dev-workflow` in Codex with a request like “Prepare a PR for the current changes and check the README.”

### 2. Settings

Copy `claude/settings.json` to `~/.claude/settings.json` (or merge it into an existing one), then fix the two machine-specific placeholders inside it:

- `env.TMPDIR` — point at a tmp dir on the new machine, or delete the key
- `statusLine.command` — replace the `<ADJUST: path to your bun binary>` placeholder with the output of `which bun` on the new machine (only needed if you use the `claude-hud` statusline)

### 3. Plugins

`enabledPlugins` and `extraKnownMarketplaces` in `settings.json` are usually enough for Claude Code to auto-discover and offer to install everything on next launch. If it doesn't, add marketplaces and install plugins manually:

```
/plugin marketplace add anthropics/claude-plugins-official   # superpowers, code-simplifier, discord, frontend-design
/plugin marketplace add obra/superpowers-marketplace         # superpowers' own marketplace
/plugin marketplace add jarrodwatts/claude-hud
/plugin marketplace add openai/codex-plugin-cc
/plugin marketplace add Nugkta/paper-writer

/plugin install superpowers@claude-plugins-official
/plugin install code-simplifier@claude-plugins-official
/plugin install discord@claude-plugins-official
/plugin install frontend-design@claude-plugins-official
/plugin install claude-hud@claude-hud
/plugin install codex@openai-codex
/plugin install paper-writer@paper-writer
```

### 4. CLAUDE.md

Copy the `CLAUDE-<machine>.md` for this machine to wherever that machine's `CLAUDE.md` lives, renamed to `CLAUDE.md`.

### 5. GPU scripts (Isambard)

Copy `scripts/gpu-reserve.sh` and `scripts/gpu-status.sh` to your home directory, then start a reservation with `sbatch ~/gpu-reserve.sh` and check it with `bash ~/gpu-status.sh`.

## Updating this repo

Copy changes worth keeping from your local skill or configuration directory into a branch here. Sync is manual. In each PR, [note the README impact](.github/pull_request_template.md), including any changes to paths or restore commands.
