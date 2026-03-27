# Agent Memory Setup (Instructions for Claude)

This file contains instructions for you, Claude, to set up agent-memory for the user. Follow these steps interactively. Ask the user for input when needed. Do not skip steps.

## Pre-flight

1. Confirm you are running inside the cloned `agent-memory` repo by checking that this file (`SETUP.md`) exists in the current directory.
2. Detect the OS and username:
   ```bash
   uname -s    # Darwin = macOS, Linux = Linux
   whoami       # OS username
   ```
3. Compute the Claude Code path encoding:
   - macOS: `-Users-<username>`
   - Linux: `-home-<username>`

## Step 1: Collect user info

Ask the user for the following (one message, not one at a time):
- **GitHub username** (e.g., `octocat`)
- **GitHub noreply email** -- tell them to find it at https://github.com/settings/emails. It looks like `12345+username@users.noreply.github.com`. If they can't find it, offer to open the page for them.

## Step 2: Create symlinks

Back up any existing files, then create all symlinks. Use the detected OS username and path encoding from pre-flight.

```bash
ENCODED_PATH="-Users-$(whoami)"  # or -home-$(whoami) on Linux

mkdir -p ~/.claude/projects/${ENCODED_PATH} ~/.claude/skills

# Back up existing files
[ -f ~/.claude/settings.json ] && mv ~/.claude/settings.json ~/.claude/settings.json.bak
[ -f ~/.claude/CLAUDE.md ] && mv ~/.claude/CLAUDE.md ~/.claude/CLAUDE.md.bak
[ -d ~/.claude/projects/${ENCODED_PATH}/memory ] && mv ~/.claude/projects/${ENCODED_PATH}/memory ~/.claude/projects/${ENCODED_PATH}/memory.bak

# Core symlinks
ln -sfn "$(pwd)/CLAUDE.md" ~/.claude/CLAUDE.md
ln -sfn "$(pwd)/settings/settings.json" ~/.claude/settings.json
ln -sfn "$(pwd)" ~/.claude/projects/${ENCODED_PATH}/memory

# Skills
for skill in "$(pwd)"/skills/*/; do
  [ -d "$skill" ] && ln -sfn "$skill" ~/.claude/skills/"$(basename "$skill")"
done
```

Tell the user what you did: which symlinks were created, whether any backups were made.

## Step 3: Create local settings

```bash
cp "$(pwd)/settings/settings.local.example.json" ~/.claude/settings.local.json
```

Tell the user that `settings.local.json` is for machine-specific overrides and is gitignored.

## Step 4: Fill in placeholders

Using the info collected in Step 1, replace all placeholders in `CLAUDE.md`:
- `YOUR_GITHUB_USERNAME` -> their GitHub username
- `YOUR_GITHUB_NOREPLY_EMAIL` -> their noreply email
- `YOUR_USERNAME` -> their OS username (from `whoami`)

Do the same for `commands/bootstrap.md`:
- `YOUR_GITHUB_USERNAME` -> their GitHub username
- `YOUR_USERNAME` -> their OS username

## Step 5: Configure git remote

If the user forked this repo, the remote already points to their fork. If they cloned the template directly, they need to change the remote:

```bash
git remote get-url origin
```

If the remote still points to the template repo, ask the user if they've created their own repo on GitHub. If yes, update the remote. If no, offer to create one:

```bash
gh repo create <their-username>/agent-memory --private --source=. --push
```

Ask whether they want the repo **private** (recommended) or **public**.

## Step 6: Project context (optional)

Ask the user: "Do you want to fill in your project context now, or leave it for later?"

If yes, ask them to briefly describe:
- What they're working on
- Key repos (if any)
- Team members Claude should know about
- Any workflow conventions

Then fill in the `Current Project Context` section of `CLAUDE.md` with their answers.

If no, tell them they can fill it in later by editing the section in `CLAUDE.md`.

## Step 7: Verify

Run verification:
```bash
ls -la ~/.claude/CLAUDE.md ~/.claude/settings.json ~/.claude/skills/
cat ~/.claude/projects/${ENCODED_PATH}/memory/MEMORY.md
```

Confirm all symlinks resolve and the memory index is readable.

## Step 8: Commit and push

Commit the personalized changes:
```bash
git add -A && git commit -m "Personalize agent-memory setup" && git push
```

## Done

Tell the user:
- Setup is complete. Every new Claude Code session will now read their configuration from this repo.
- To set up another machine, clone the repo there and run this setup again (or use `commands/bootstrap.md`).
- To add memories, skills, or commands, see `MEMORY.md` for instructions.
- The sync protocol (pull on start, commit+push after changes) keeps everything current across machines.
