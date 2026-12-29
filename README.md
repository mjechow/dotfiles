# dotfiles

Personal dotfiles managed with [GNU Stow](https://www.gnu.org/software/stow/).

## Packages

| Package                 | Stow target        | Contents                                         |
|-------------------------|--------------------|--------------------------------------------------|
| `claude`                | `~/.claude/`       | Claude Code global config, hooks, slash commands |
| `claude-extras`         | `~/.claude/rules/` | Optional: additional global instructions         |
| `claude-drink-reminder` | `~/.claude/rules/` | Optional: drink reminder every 2 hours          |

### claude

- `CLAUDE.md` — global instructions for all projects (communication style, safety rules,
  architecture guidance, version control)
- `settings.json` — permissions allowlist, pre-tool-use hooks, UI preferences
- `hooks/check-secrets.sh` — blocks Read/Edit/Bash calls whose path or command names a secret file (`.key`,
  `.secret`, `pwd.env`, `secret.backup`) anywhere in it; `*.example` templates stay readable. Indirect access
  (globbing scripts, `find`) is not caught
- `commands/commit.md` — `/commit` slash command: runs pre-commit, then creates a conventional commit
- `commands/todos.md` — `/todos` slash command: collects open tasks across all working directories

#### VS Code

VS Code's Copilot Chat can also read `CLAUDE.md` files directly — no separate config needed. Setting
`chat.useClaudeMdFile` (VS Code `settings.json`) attaches `CLAUDE.md` at the workspace root,
`.claude/CLAUDE.md`, and `~/.claude/CLAUDE.md` (this repo's stowed file) as always-on instructions,
the same way `AGENTS.md` works. To enable it globally: `Ctrl+Shift+P` → "Preferences: Open User
Settings (JSON)" → add:

```json
"chat.useClaudeMdFile": true
```

### claude-extras, claude-drink-reminder

Opt-in per machine. Claude Code loads `~/.claude/rules/` in every project, in addition to `CLAUDE.md`.

- `rules/extras.md` — instructions that do not apply on every machine
- `rules/drink-reminder.md` — has Claude schedule the reminder in each session. It fires only while that
  session is open and idle, up to 30 minutes late, and once per open session

## Install

```bash
# Prerequisites
sudo apt install stow   # Debian/Ubuntu
# or: brew install stow

# Clone
git clone git@github.com:mjechow/dotfiles.git ~/dotfiles
cd ~/dotfiles

# Register the clean filter for claude/.claude/settings.json (needs jq)
git config filter.claude-settings.clean "jq 'del(.model, .effortLevel, .modelSettings)'"

# Stow a package (creates symlinks in ~)
stow claude

# Optional packages, only on machines that need them (stow -D <package> removes one)
stow claude-extras
stow claude-drink-reminder
```

`stow claude` creates symlinks inside `~/.claude/` pointing into `~/dotfiles/claude/.claude/`.

`claude/.claude/settings.json` is flagged `skip-worktree`, so a `git pull` carrying changes to it
aborts. To take those changes:

```bash
git update-index --no-skip-worktree claude/.claude/settings.json
git stash && git pull && git stash pop   # resolve, keeping local model/effortLevel
git update-index --skip-worktree claude/.claude/settings.json
```

## Development

```bash
pip install pre-commit
pre-commit install
```

CI runs `pre-commit run --all-files` on every push/PR to `main`
([.github/workflows/ci.yml](.github/workflows/ci.yml)); hooks are defined in
[.pre-commit-config.yaml](.pre-commit-config.yaml).

## Notes

- `~/.claude/settings.local.json` is machine-local (permissions specific to each host) and not tracked.
- `model`, `effortLevel` and `modelSettings` (per-model effort) are stripped from
  `claude/.claude/settings.json` by the clean filter declared in [.gitattributes](.gitattributes):
  `/model` and `/config` write them into the stowed file, but they stay out of the index. They live
  only in the working copy — a `git checkout` of that file drops them.
- The hooks assume `jq` is available on `PATH`.

## License

[Unlicense](LICENSE) — public domain.
