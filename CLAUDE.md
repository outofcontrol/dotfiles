# CLAUDE.md

## What this is

Personal macOS dotfiles repository. This is a collection of shell config, vim config, git config, and setup scripts that get symlinked into `$HOME`.

## Installation flow

Two entry points, both interactive (they prompt with `read -p` for confirmation before doing anything):

- `./bootstrap` — asks for confirmation, then `sudo -v` and sources `installscript`.
- `installscript` — asks separately whether to create symlinks, create directories, set up Homebrew, and/or run macOS defaults scripts. Each step is independently opt-in. Directories are created before symlinks so that `~/.config` and `~/.zsh` exist when links are made.

Symlink targets (`mkLink` in `installscript`) map repo paths into `$HOME`:

| Repo path         | Symlinked to     |
| ----------------- | ---------------- |
| `shell/vim`       | `~/.vim`         |
| `shell/vimrc`     | `~/.vimrc`       |
| `shell/zshrc`     | `~/.zshrc`       |
| `config/git`      | `~/.config/git`  |
| `shell/zprofile`  | `~/.zprofile`    |
| `shell/ideavimrc` | `~/.ideavimrc`   |
| `shell/hushlogin` | `~/.hushlogin`   |
| `config/zed/{settings,keymap,tasks}.json` | `~/.config/zed/<file>` (one link per file) |
| `config/atuin/config.toml` | `~/.config/atuin/config.toml` |
| `claude/settings.json` | `~/.claude/settings.json` |
| `claude/CLAUDE.md` | `~/.claude/CLAUDE.md` |
| `claude/statusline.sh` | `~/.claude/statusline.sh` |
| `claude/skills/<name>` | `~/.claude/skills/<name>` (one link per skill) |
| `claude/commands/<name>.md` | `~/.claude/commands/<name>.md` (one link per command) |
| `claude/agents/<name>.md` | `~/.claude/agents/<name>.md` (one link per agent) |
| `~/.dotfiles-custom/claude/...` | same targets, linked after the public ones so a private file overrides or adds to them |

`mkLink` replaces an existing symlink. A real (non-symlink) file or directory at the destination is moved to `<dest>.bak` and recorded in the failure log, then linked over. Claude Code rewrites `~/.claude/settings.json` in place (for example on "always allow"), which replaces the link with a real file; re-run the symlink step to restore it, and keep machine-local permission grants in `~/.claude/settings.local.json` instead.

Setup scripts (only run if the user opts in):

- `setup/brew-defaults.sh` — installs Homebrew and a long list of CLI tools/casks (vim, wget, httpie, gh, sqlmap, awscli, ansible, doctl, atuin, pure prompt, fnm, zsh-vi-mode, orbstack, podman-desktop, iterm2, brave, etc).
- `setup/macos-defaults.sh` — sets macOS system defaults (computer name and timezone are prompted for, UI/UX prefs, based on Mathias Bynens' / Freek Van der Herten's dotfiles). Also enables Remote Login (SSH) restricted to key auth and the current user, but only if `~/.dotfiles-custom/ssh/authorized_keys` holds at least one public key; those keys are appended to `~/.ssh/authorized_keys` and the sshd restrictions go in `/etc/ssh/sshd_config.d/010-dotfiles.conf`.
- `setup/misc-defaults.sh` — sets up Podman zsh completions, fetches oh-my-zsh's `git.plugin.zsh` standalone (no full oh-my-zsh framework), installs the iTerm2 profile from `config/iterm/OOC.json` as a dynamic profile, runs the Lerd installer if `lerd` is missing, and sets Lerd's Node version manager to fnm (`lerd node:manager fnm`, the default is nvm).
- `setup/sync-from-machine.sh` — the reverse direction. Pulls live state back into the repos: Zed's installed extensions into the `auto_install_extensions` block of `config/zed/settings.json`, the iTerm "OOC" profile into `config/iterm/OOC.json`, and the MCP servers from `~/.claude.json` into `claude/mcp.json`. Run it after changing any of those on the live machine, then review and commit both repos.
- `setup/lib.sh` — sourced by every setup script. `try <cmd>` runs a step and records it on failure instead of aborting; `check <label> <cmd>` records a missing expected outcome. Both append to `$DOTFILES_FAILURES` (`~/.dotfiles-install-failures.log`), which `installscript` truncates at start and prints with `report_failures` at the end, exiting 1 if anything was recorded. Wrap any new install step in `try` and add a `check` for what it should have produced.
- `setup/claude-defaults.sh` — registers the user-scoped MCP servers declared in `claude/mcp.json` and, if present, `~/.dotfiles-custom/claude/mcp.json` via `claude mcp add-json`, skipping any that already exist.

## Claude Code config

`claude/` holds the portable parts of the global Claude Code config. `~/.claude` itself is never symlinked because it also holds runtime state (sessions, caches, `plugins/`, `skills/synced/`), and `~/.claude.json` is never tracked because it mixes account identifiers, per-project history and caches with the one thing we want from it (`mcpServers`).

- `claude/settings.json` — permissions, sandbox, model, status line, enabled plugins. Paths use `~`, not an absolute home. The podman socket under `/var/folders/...` is machine-specific and will need editing on a new Mac.
- `claude/CLAUDE.md` — global user instructions.
- `claude/skills/` — only skills authored or vendored here. Claude's own `skills/synced/` is deliberately left out.
- `claude/commands/` — custom slash commands.
- `claude/agents/` — custom subagents, one Markdown file per agent.
- `claude/mcp.json` — MCP servers to register. Edit this and re-run `setup/claude-defaults.sh` rather than editing `~/.claude.json` by hand. Removing a server here does not unregister it (use `claude mcp remove`).

`~/.dotfiles-custom/claude/` is an optional private overlay with the same layout. It is for config that must not be public (client-specific skills, MCP servers with credentials). `mkClaudeLinks` links it after the public directory, so a private file with the same name wins. Nothing in it is required.

Adding a new skill, command or agent means dropping it into the matching directory under `claude/` (or the private overlay) and re-running the symlink step (or linking it by hand); `mkClaudeLinks` links whatever is present and skips directories that are empty.

## Shell config structure

`shell/zshrc` is the real `.zshrc` and is intentionally ordered:

1. Base env vars, PATH (built from `brew --prefix`; keg-only curl and the GNU `gnubin` directories are prepended so GNU ls/find/sed/grep/awk/tar shadow the BSD ones), phpbrew.
2. Completion system (`fpath` before `compinit`).
3. `pure` prompt.
4. SSH agent (keychain-backed).
5. Sources `~/.zsh/git.plugin.zsh`, then this repo's `shell/{exports,aliases,functions}`, then an optional `~/.dotfiles-custom/shell/{exports,aliases,functions,zshrc}` for machine-local/private overrides not tracked in git.
6. zsh plugins (autosuggestions, vi-mode).
7. Tool integrations (fnm, atuin).
8. `zsh-patina` activation — **must stay last** in the file.

`~/.dotfiles-custom/` where anything private/machine-specific that shouldn't live in this public repo. When adding personal secrets, machine-specific aliases, etc., they belong there, not in `shell/aliases` or `shell/exports`.

PHP, Composer, Node (via fnm) and databases come from Lerd (installed by `misc-defaults.sh`), not Homebrew. `shell/functions` includes Laravel/PHP-oriented helpers (`p`/`pf` run pest if present, else phpunit; `tinker`; `db`/`opendb` for reading Laravel's `.env` DB credentials; `scheduler` loops `php artisan schedule:run`).

## Git config

`config/git/config` is symlinked to `~/.config/git/config` and is the canonical gitconfig: user identity, many aliases (`co`, `st`, `lg`, `poh`, etc.), `pull.rebase=false`, `push.autoSetupRemote=true`, `init.defaultBranch=main`. `config/git/ignore` is the global excludesfile equivalent, referenced from this same config.

`core.hooksPath` points at `~/.config/git/hooks` (`config/git/hooks/`), which applies to every repo on the machine. Each hook name there is a symlink to `_run`. `_run` scans for secrets, then runs the repo's own `.git/hooks/<name>` if it is executable, because `core.hooksPath` stops git from looking there itself.

- `pre-commit` runs `git secrets --pre_commit_hook` and `gitleaks git --pre-commit --staged`. `commit-msg` and `prepare-commit-msg` run the matching git-secrets hooks.
- A scanner that is not installed is skipped with a warning on stderr.
- The git-secrets patterns live in the `[secrets]` section of `config/git/config`. Write whitespace as `[[:space:]]`, not `\s`. git-secrets scans staged content with `git grep -E`, and Apple's regex library does not treat `\s` as whitespace there.
- A repo that sets its own `core.hooksPath` (husky does) bypasses the global hooks.
- To hook a new event, add a symlink to `_run` named after it.

## Vim

`shell/vimrc` is a fairly minimal classic vimrc. Plugins are managed via Vundle (`shell/vim/plugins.vim`, git submodule at `shell/vim/bundle/Vundle.vim`). The submodule must be initialized (`git submodule update --init --recursive`, also done automatically by `brew-defaults.sh`), then `misc-defaults.sh` runs `vim +PluginInstall +qall` to fetch the rest into `shell/vim/bundle/`, which is gitignored. `vimrc` sources `plugins.vim` first, before anything else.

## Zed

`config/zed/` holds Zed's `settings.json`, `keymap.json` and `tasks.json`, linked file by file because Zed keeps a prompt database in the same directory. Extensions are not tracked as files. Zed installs whatever is listed under `auto_install_extensions` on launch, and `sync-from-machine.sh` regenerates that list from the extensions actually installed. `settings.json` is JSONC (comments allowed), so edit it with a text editor, not `jq`.

## iTerm2

`config/iterm/OOC.json` is the exported "OOC" profile (Fira Code 15, inline colours). `misc-defaults.sh` copies it into iTerm's DynamicProfiles folder. The file must be a dynamic profile document (`{"Profiles": [ ... ]}`). iTerm's own "Save Profile as JSON" export writes a bare profile object, which iTerm then refuses to load. To update it, run `setup/sync-from-machine.sh`, which reads the live profile from iTerm's plist and writes the wrapped form; do not hand-edit the GUID.

## Making changes

- This repo is meant to be safe to re-run: setup scripts are idempotent-ish (checked with `command -v` / file-existence guards) but not fully so — read before re-running `brew-defaults.sh` or `macos-defaults.sh`, since they contain `sudo` calls and system-level changes (computer name, `defaults write`, service installs).
- Keep secrets and machine-specific config out of tracked files; use `~/.dotfiles-custom/` instead.
- GNU coreutils/findutils/sed/grep/awk/tar shadow the BSD tools once `zshrc` is loaded, so `shell/aliases` and `shell/functions` may use GNU syntax. `bootstrap`, `installscript` and everything in `setup/` run on a fresh Mac before that, with only Apple's BSD tools, so they must stick to flags both implementations accept (no `sed -i ''` vs `sed -i`, no `readlink -f`, no `date -v`).
- There is no test suite or CI; validate shell changes by sourcing them (`source shell/zshrc` or `zsh -n <file>` for a syntax check) rather than assuming correctness.
