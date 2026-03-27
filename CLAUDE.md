# Global Claude Code Context

## First-Time Setup

If the user asks you to "set this up", "set up agent memory", or similar, read `SETUP.md` in this repo and follow its instructions step by step. It will walk you through creating symlinks, collecting the user's info, and personalizing this file.

## Source of Truth

`~/GitHub/agent-memory/` is the **single source of truth** for all Claude Code configuration, memories, skills, commands, and preferences. Local `~/.claude/` paths are symlinked from this repo -- never edit them directly.

If the repo is not cloned locally:
```bash
mkdir -p ~/GitHub
git clone git@github.com:YOUR_GITHUB_USERNAME/agent-memory.git ~/GitHub/agent-memory
```

## Sync Protocol (Mandatory)

### On session start: PULL

Before reading any files from this repo, pull latest changes:
```bash
git -C ~/GitHub/agent-memory pull
```

### After any change: COMMIT AND PUSH

Every change to agent-memory must be committed and pushed immediately -- not batched, not deferred. This is non-negotiable. Other sessions and machines depend on the remote being current.

```bash
cd ~/GitHub/agent-memory && git add -A && git commit -m "describe change" && git push
```

Do this after every discrete change (new memory, skill edit, settings tweak, etc.). Do not accumulate uncommitted changes.

## What Does NOT Belong in agent-memory

**Project/task status, progress tracking, and work-in-progress details must never be stored here.** That information belongs in the relevant git project's issues, PRs, or docs. agent-memory is for durable cross-project preferences, references, and context -- not ephemeral task state.

## Symlink Map

These symlinks connect `~/.claude/` to agent-memory. They must exist. If any are missing, recreate them.

| Local path | Target in agent-memory |
|---|---|
| `~/.claude/CLAUDE.md` | `~/GitHub/agent-memory/CLAUDE.md` |
| `~/.claude/settings.json` | `~/GitHub/agent-memory/settings/settings.json` |
| `~/.claude/projects/-Users-YOUR_USERNAME/memory` | `~/GitHub/agent-memory` |
| `~/.claude/skills/*` | `~/GitHub/agent-memory/skills/*` (one symlink per skill) |

To verify:
```bash
ls -la ~/.claude/CLAUDE.md ~/.claude/settings.json ~/.claude/projects/-Users-YOUR_USERNAME/memory ~/.claude/skills/
```

To recreate a missing symlink:
```bash
ln -sfn ~/GitHub/agent-memory/CLAUDE.md ~/.claude/CLAUDE.md
ln -sfn ~/GitHub/agent-memory/settings/settings.json ~/.claude/settings.json
ln -sfn ~/GitHub/agent-memory ~/.claude/projects/-Users-YOUR_USERNAME/memory
# For each skill:
ln -sfn ~/GitHub/agent-memory/skills/<skill-name> ~/.claude/skills/<skill-name>
```

## Repo Contents

**All** of the following are edited exclusively in `~/GitHub/agent-memory/`, never in `~/.claude/`:

- **Memories** -- `reference_*.md`, `user_*.md`, `MEMORY.md`
- **Config** -- `CLAUDE.md`, `PATHS.md`, `MACHINE_SETUP.md`
- **Settings** -- `settings/settings.json`, `settings/settings.local.example.json`
- **Skills** -- `skills/<skill-name>/SKILL.md` (each symlinked into `~/.claude/skills/`)
- **Commands** -- `commands/` (bootstrap, advise, document, and agent-specific variants)

## Rules and Preferences

<!-- Customize these to match your workflow. The examples below are a starting point. -->

### Writing Style
- **No em dashes** -- Never use em dashes in any output: plain text, code comments, commit messages, documentation, or any other writing. Use alternatives like commas, parentheses, colons, semicolons, or separate sentences instead.

### Git
- **No co-author lines** -- Do not add "Co-Authored-By: Claude" to commit messages. Commit under the user's name only.
- **PR descriptions** -- Describe what the content is, not how it was created. Skip test plan sections unless explicitly requested.
- **Email privacy** -- GitHub has email privacy enabled. Git must use the noreply address: `git config --global user.email "YOUR_GITHUB_NOREPLY_EMAIL"`. If a push is rejected with `GH007: Your push would publish a private email address`, fix the email and amend the commit.

### Repos and Tooling
- **Repo location** -- Create new repos/projects in `~/GitHub/`, not `/tmp` or `~/Documents/`.
- **Virtual environments** -- Use `uv` (e.g., `uv venv --seed <name> --python 3.13`), not `python -m venv` or `conda`.

### File Handling
- **Don't overwrite originals** -- When cleaning up or restructuring content, write to new files instead of overwriting originals. Only overwrite if explicitly told to replace.

## Current Project Context

<!-- Replace this section with your active project context. Include:
     - What you're working on and why
     - Key repos (with URLs if helpful)
     - Team members Claude should know about
     - Workflows (e.g., "PRs require 1 approval", "docs go in this repo")
     Example:

### My Project
I work on Acme Dashboard, an internal analytics tool. Key repos: acme/dashboard (React frontend),
acme/api (Node.js backend). Alice is tech lead, Bob handles backend.

#### Workflows
- All docs go into acme/docs via PR. Main branch is protected.
- Tasks are tracked as GitHub issues on acme/dashboard.
-->

## Skills

Skills live in `~/GitHub/agent-memory/skills/<skill-name>/SKILL.md` and are symlinked into `~/.claude/skills/` for Claude Code discovery.

When creating a new skill:
1. Create `~/GitHub/agent-memory/skills/<skill-name>/SKILL.md`
2. Symlink: `ln -sfn ~/GitHub/agent-memory/skills/<skill-name> ~/.claude/skills/<skill-name>`
3. Commit and push agent-memory immediately

## Knowledge Base

<!-- If you maintain a knowledge base (Obsidian vault, Markdown repo, Notion export, etc.),
     reference it here so Claude knows where to find and update your notes.
     Example:

An Obsidian vault at `~/GitHub/my-notes` contains notes, research, and project docs. Clone if missing:
```bash
git clone git@github.com:YOUR_GITHUB_USERNAME/my-notes.git ~/GitHub/my-notes
```
-->

## Key References
- Key paths: `~/GitHub/agent-memory/PATHS.md`
- Machine setup: `~/GitHub/agent-memory/MACHINE_SETUP.md`
- Bootstrap (new machine): `~/GitHub/agent-memory/commands/bootstrap.md`
