# claude-setup

Personal Claude Code configuration, kept here so it can be restored on any machine. [Devogatari](skills/devogatari/SKILL.md) and [Somehow I Plan](skills/somehow-i-plan/SKILL.md) also work together in Codex.

## Repository layout

Copy [skills](skills/) and [subagents](agents/) into the corresponding directories under `~/.claude/`. The [claude](claude/) directory holds settings and project templates to choose from. The [scripts](scripts/) directory contains optional Slurm helpers.

### Skills (`~/.claude/skills/`)

- [Devogatari](skills/devogatari/SKILL.md) (`/devogatari`) coordinates feature development and research, reviews repository structure, and maintains a labbook and its index. For each PR it checks the root and affected module READMEs and records what changed or why no edit was needed.
- [Somehow I Plan](skills/somehow-i-plan/SKILL.md) (`/somehow-i-plan`) clarifies design decisions before implementation. Devogatari calls it for new features. You can also request it directly.
- [Writing experiment reports](skills/writing-experiment-reports/SKILL.md) turns a finished experiment or analysis into a report in the order the work happened. It supports chat, Markdown and a [standalone HTML template](skills/writing-experiment-reports/template.html).
- [Use Opus 4.6](skills/use-opus-4-6/SKILL.md) has an Opus 4.6 subagent rewrite the final report for readability. It needs the [Opus writer](agents/opus-4-6-writer.md).

### Subagents (`~/.claude/agents/`)

- [Fable specialist](agents/fable-specialist.md) handles substantial implementation, architecture, complex debugging, code audits and scientific analysis under the CSF3 and Isambard delegation rules.
- [Opus writer](agents/opus-4-6-writer.md) is pinned to `claude-opus-4-6` for `use-opus-4-6`.

### Claude settings and project templates

[claude/settings.json](claude/settings.json) holds the user settings template for plugins, model selection, permissions and UI preferences. Choose one project template for each environment.

| Environment | Source file | Project instructions |
| --- | --- | --- |
| Mac | [CLAUDE-mac.md](claude/templates/CLAUDE-mac.md) | Documentation, feature notes and lab notebooks |
| CSF3 | [CLAUDE-csf.md](claude/templates/CLAUDE-csf.md) | uv environment and specialist delegation |
| Isambard | [CLAUDE-isam.md](claude/templates/CLAUDE-isam.md) | uv environment and specialist delegation |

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

#### Install Devogatari and Somehow I Plan

Run the following from the repository root in Bash. Choose one destination. Install both skills from the same commit on each machine so Devogatari can find its planner. Each skill includes Codex UI metadata in `agents/openai.yaml`. Back up local edits before replacing an existing copy.

When upgrading, move any old `dev-workflow` and `deep-planning` folders outside the skills directory after copying the new pair. Update shortcuts and scripts to use the new names.

```bash
dest="$HOME/.claude/skills"
# For Codex, use this destination instead
# dest="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$dest"
cp -R skills/somehow-i-plan skills/devogatari "$dest/"
```

Try `/devogatari` in Claude Code or `$devogatari` in Codex with a request like “Prepare a PR for the current changes and check the README.” To plan a feature separately, use `/somehow-i-plan` in Claude Code or `$somehow-i-plan` in Codex.

### 2. Settings

Review the model and permission settings in `claude/settings.json` before copying it to `~/.claude/settings.json` or merging it with an existing file.

For `claude-hud`, run `command -v node` on the target machine. In your local copy, replace the absolute Node path after `exec` in `statusLine.command` with the path you found. If you do not use the status line, omit the `statusLine` section.

### 3. Plugins

The following commands mirror the five enabled plugins in `claude/settings.json`. In Claude Code, add any missing marketplaces and install only the plugins you still need.

```
/plugin marketplace add anthropics/claude-plugins-official
/plugin marketplace add jarrodwatts/claude-hud
/plugin marketplace add openai/codex-plugin-cc
/plugin marketplace add Nugkta/paper-writer

/plugin install superpowers@claude-plugins-official
/plugin install frontend-design@claude-plugins-official
/plugin install claude-hud@claude-hud
/plugin install codex@openai-codex
/plugin install paper-writer@paper-writer
```

### 4. CLAUDE.md

Copy the appropriate file from [claude/templates/](claude/templates/) to the target project's root as `CLAUDE.md`. If the project already has instructions, merge the relevant sections.

**Upgrading an existing checkout?** The three `CLAUDE-*.md` files moved from the repository root to `claude/templates/` with their names and contents unchanged. Update any copy scripts that used the old paths. Existing installed copies need no changes.

### 5. GPU scripts (Isambard)

Copy `scripts/gpu-reserve.sh` and `scripts/gpu-status.sh` to your home directory, then start a reservation with `sbatch ~/gpu-reserve.sh` and check it with `bash ~/gpu-status.sh`.

## Updating this repo

Copy changes worth keeping from your local skill or configuration directory into a branch here. Sync is manual. In each PR, [note the README impact](.github/pull_request_template.md), including any changes to paths or restore commands.
