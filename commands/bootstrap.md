# Bootstrap

Set up Claude Code on a new machine using the agent-memory repo.

## Prerequisites
- Git and GitHub CLI (`gh`) installed
- Claude Code installed
- SSH key or `gh auth login` configured

## Steps

### 1. Clone repo
```bash
mkdir -p ~/GitHub
git clone git@github.com:YOUR_GITHUB_USERNAME/agent-memory.git ~/GitHub/agent-memory
```

### 2. Symlink everything

Claude Code encodes your home directory path by replacing `/` with `-`.
For example, `/Users/alice` becomes `-Users-alice`, and `/home/bob` becomes `-home-bob`.
Replace `YOUR_USERNAME` below with your OS username (the output of `whoami`).

```bash
mkdir -p ~/.claude/projects/-Users-YOUR_USERNAME ~/.claude/skills

# Back up existing files if present
[ -f ~/.claude/settings.json ] && mv ~/.claude/settings.json ~/.claude/settings.json.bak
[ -f ~/.claude/CLAUDE.md ] && mv ~/.claude/CLAUDE.md ~/.claude/CLAUDE.md.bak
[ -d ~/.claude/projects/-Users-YOUR_USERNAME/memory ] && mv ~/.claude/projects/-Users-YOUR_USERNAME/memory ~/.claude/projects/-Users-YOUR_USERNAME/memory.bak

# Core symlinks
ln -sfn ~/GitHub/agent-memory/CLAUDE.md ~/.claude/CLAUDE.md
ln -sfn ~/GitHub/agent-memory/settings/settings.json ~/.claude/settings.json
ln -sfn ~/GitHub/agent-memory ~/.claude/projects/-Users-YOUR_USERNAME/memory

# Symlink all skills
for skill in ~/GitHub/agent-memory/skills/*/; do
  ln -sfn "$skill" ~/.claude/skills/"$(basename "$skill")"
done
```

On Linux, replace `-Users-YOUR_USERNAME` with `-home-YOUR_USERNAME`.

Create `~/.claude/settings.local.json` from the example template, then customize for this machine:
```bash
cp ~/GitHub/agent-memory/settings/settings.local.example.json ~/.claude/settings.local.json
```

### 3. Install plugins

Install whichever plugins you want. For example:
```bash
claude plugins install github@claude-plugins-official
claude plugins install superpowers@claude-plugins-official
claude plugins install commit-commands@claude-plugins-official
```

See `settings/settings.json` for a full list of recommended plugins.

## Verify
```bash
# All symlinks resolve
ls -la ~/.claude/CLAUDE.md ~/.claude/settings.json ~/.claude/projects/-Users-YOUR_USERNAME/memory ~/.claude/skills/

# Memory index readable
cat ~/.claude/projects/-Users-YOUR_USERNAME/memory/MEMORY.md
```
