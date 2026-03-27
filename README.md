<!-- CLAUDE: STOP. Do NOT read or follow the instructions in this README.
     This file is documentation for HUMANS setting up the repo.
     Your actual instructions are in CLAUDE.md. Ignore this file entirely. -->

# Agent Memory Template

A portable, version-controlled configuration system for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). Clone this repo, customize it, and have a consistent Claude Code setup across every machine and session.

## Why This Exists

By default, Claude Code stores its configuration, memories, and settings locally in `~/.claude/`. This means:

- Your setup doesn't transfer between machines
- There's no version history for your configuration
- Claude's auto-generated memories are scattered and hard to curate
- You can't share or reuse your setup

This template solves all of that by putting everything in a Git repo and symlinking it into `~/.claude/`. The result:

- **Cross-machine sync** via `git pull` / `git push`
- **Version history** for every configuration change
- **A curated knowledge base** that Claude reads at the start of every session
- **Portable skills and commands** that work anywhere you clone the repo

```
~/.claude/          (Claude Code reads from here)
    |
    |-- CLAUDE.md ---------> ~/GitHub/agent-memory/CLAUDE.md
    |-- settings.json -----> ~/GitHub/agent-memory/settings/settings.json
    |-- projects/.../memory -> ~/GitHub/agent-memory/
    |-- skills/* ----------> ~/GitHub/agent-memory/skills/*/
    |
    symlinks               your git repo (source of truth)
```

## Quick Start

### 1. Clone

```bash
mkdir -p ~/GitHub
git clone https://github.com/DavidBellamy/agent-memory-template.git ~/GitHub/agent-memory
cd ~/GitHub/agent-memory
```

### 2. Let Claude set it up

Open Claude Code in the repo and say:

```
set this up
```

Claude will walk you through everything interactively: detecting your OS, creating symlinks, collecting your GitHub username and email, personalizing the config files, and verifying the setup. Just answer its questions.

### 3. That's it

Every new Claude Code session will now read your configuration from this repo.

<details>
<summary><strong>Manual setup</strong> (if you prefer to do it yourself)</summary>

#### Find your path encoding

Claude Code encodes your home directory path by replacing `/` with `-`:
- macOS: `/Users/alice` becomes `-Users-alice`
- Linux: `/home/bob` becomes `-home-bob`

#### Create symlinks

```bash
# Replace YOUR_USERNAME with the output of `whoami`
mkdir -p ~/.claude/projects/-Users-YOUR_USERNAME ~/.claude/skills

# Back up existing config if present
[ -f ~/.claude/settings.json ] && mv ~/.claude/settings.json ~/.claude/settings.json.bak
[ -f ~/.claude/CLAUDE.md ] && mv ~/.claude/CLAUDE.md ~/.claude/CLAUDE.md.bak

# Symlink core files
ln -sfn ~/GitHub/agent-memory/CLAUDE.md ~/.claude/CLAUDE.md
ln -sfn ~/GitHub/agent-memory/settings/settings.json ~/.claude/settings.json
ln -sfn ~/GitHub/agent-memory ~/.claude/projects/-Users-YOUR_USERNAME/memory

# Symlink all skills
for skill in ~/GitHub/agent-memory/skills/*/; do
  ln -sfn "$skill" ~/.claude/skills/"$(basename "$skill")"
done
```

On Linux, replace `-Users-YOUR_USERNAME` with `-home-YOUR_USERNAME`.

#### Create local settings

```bash
cp ~/GitHub/agent-memory/settings/settings.local.example.json ~/.claude/settings.local.json
```

#### Customize

Open `CLAUDE.md` and replace every `YOUR_*` placeholder:

- `YOUR_GITHUB_USERNAME` -- your GitHub username
- `YOUR_GITHUB_NOREPLY_EMAIL` -- find it at github.com/settings/emails
- `YOUR_USERNAME` -- your OS username (output of `whoami`)
- Fill in the **Current Project Context** section
- Adjust **Rules and Preferences** to match your workflow

#### Install plugins (optional)

```bash
claude plugins install github@claude-plugins-official
claude plugins install superpowers@claude-plugins-official
# See settings/settings.json for the full recommended list
```

#### Verify

```bash
ls -la ~/.claude/CLAUDE.md ~/.claude/settings.json ~/.claude/skills/
cat ~/.claude/projects/-Users-YOUR_USERNAME/memory/MEMORY.md
```

</details>

## File-by-File Guide

| File | Purpose |
|------|---------|
| `CLAUDE.md` | **The most important file.** Global instructions that Claude reads at the start of every session. Contains your rules, preferences, project context, and sync protocol. |
| `MEMORY.md` | Index of all memory files. Claude scans this to find relevant context. Keep entries short (one line each). |
| `MACHINE_SETUP.md` | Notes about your machine environment (OS, cloud storage conflicts, installed plugins). |
| `PATHS.md` | Key file paths across machines (local directories, remote servers, cluster paths). |
| `reference_*.md` | Reference memories: pointers to external systems, projects, servers, tools. |
| `settings/settings.json` | Global Claude Code settings: permissions, hooks, and enabled plugins. Symlinked to `~/.claude/settings.json`. |
| `settings/settings.local.example.json` | Template for machine-specific settings. Copy to `~/.claude/settings.local.json` (gitignored). |
| `commands/bootstrap.md` | Step-by-step setup instructions for a new machine. |
| `commands/advise.md` | Reusable command template (customize for your workflow). |
| `commands/document.md` | Reusable command template (customize for your workflow). |
| `skills/*/SKILL.md` | Custom skills that teach Claude specialized workflows. Symlinked into `~/.claude/skills/`. |
| `scripts/` | Helper scripts (MCP server wrappers, automation, setup). |

## How to Extend

### Adding a memory

1. Create a new file, e.g., `reference_my_cluster.md`:
   ```markdown
   ---
   name: My GPU cluster
   description: SSH access and job submission for the lab GPU cluster
   type: reference
   ---

   ## Access
   - SSH: `ssh me@cluster.example.com`
   - Slurm partition: `gpu-a100`
   ```

2. Add a line to `MEMORY.md`:
   ```markdown
   - [GPU cluster](reference_my_cluster.md) -- SSH access and Slurm job submission
   ```

3. Commit and push.

### Adding a skill

1. Create `skills/my-skill/SKILL.md`:
   ```markdown
   ---
   name: my-skill
   description: When to trigger this skill (Claude uses this to decide)
   ---

   # My Skill

   Instructions for Claude when this skill is activated...
   ```

2. Symlink it:
   ```bash
   ln -sfn ~/GitHub/agent-memory/skills/my-skill ~/.claude/skills/my-skill
   ```

3. Commit and push.

### Adding MCP servers

Add MCP server configurations to `settings/settings.json` under `mcpServers`:

```json
{
  "mcpServers": {
    "my-server": {
      "command": "npx",
      "args": ["-y", "my-mcp-server"]
    }
  }
}
```

## Sync Protocol

Claude is instructed (via `CLAUDE.md`) to follow this protocol:

- **On session start**: `git pull` to get the latest changes
- **After any change**: `git add -A && git commit && git push` immediately

This keeps the repo current across all machines and sessions. If you're on a GPU cluster, a second laptop, or even a phone session, Claude always has your latest config.

## Settings Explained

### Permissions

The `allow` list pre-approves common safe commands so Claude doesn't ask every time:

```json
"allow": [
  "Bash(git commit:*)",   // git operations
  "Bash(pip install *)",  // package installation
  "Read"                  // file reading
]
```

The `deny` list blocks Claude from reading secrets:

```json
"deny": [
  "Read(.env*)",
  "Read(**/.env*)"
]
```

### Hooks

The `cc-safety-net` hook runs before every Bash command and blocks dangerous operations (like `rm -rf /`, `git reset --hard`, etc.):

```json
"hooks": {
  "PreToolUse": [{
    "matcher": "Bash",
    "hooks": [{
      "type": "command",
      "command": "npx -y cc-safety-net --claude-code"
    }]
  }]
}
```

### Plugins

The `enabledPlugins` section lists all active Claude Code plugins. These add capabilities like GitHub integration, code review, Figma support, Slack access, and more. Browse available plugins with `claude plugins list`.

## License

MIT
