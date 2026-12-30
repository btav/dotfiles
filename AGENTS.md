# dotfiles

btav's macOS and Linux dotfiles, managed with [GNU Stow](https://www.gnu.org/software/stow/). The Linux installer currently supports Omarchy 4.5.

The installers set up development tools and apps, then link configuration for Zsh, Vim, Git, and Zed into the home directory, along with global instructions for Claude Code, Codex, Pi, and Antigravity. The macOS setup also links the Ghostty config.

## Sources of truth

- [Brewfile](Brewfile) for Homebrew formulae and casks
- [scripts/install-npm-globals.sh](scripts/install-npm-globals.sh) for macOS global npm packages
- [scripts/linux.sh](scripts/linux.sh) for Linux packages and the mise pnpm pin
- [scripts/stow-sync.sh](scripts/stow-sync.sh) for the Stow package lists (`STOW_PKGS`) on each platform
- [skills](skills/) (a Git submodule) for shared AI coding-agent skills

## Install

```sh
git clone --recurse-submodules https://github.com/btav/dotfiles.git
cd dotfiles
./install.sh
```

`./install.sh --dry-run` previews the setup. The entry points select the platform automatically.

### macOS

The installer:

- installs Homebrew and the dependencies in `Brewfile`
- installs nvm, a stable Rust toolchain, and Python 3.13 through uv
- syncs submodules and installs global npm packages and shared skills
- backs up conflicting config files before stowing this repository's config
- copies the `~/.zshenv.local` and `~/.zshrc.local` examples into place when the files are missing

### Linux

Run the installer as a regular user with `omarchy` and `mise` on `PATH`. It uses `omarchy pkg add` to install missing Arch packages and Stow to link the Zsh, Vim, Zed, and Git configs and the global agent instructions. It reports and skips conflicts with existing files and symlinks. The Git delta include is added only when the managed delta config is linked.

Run `zsh` from Foot or another terminal to use this repo's interactive shell. The system's mise defaults supply Node, Codex, Claude Code, Pi, Antigravity CLI (`agy`), and uv. The installer adds `pnpm@12` to the personal mise config and links the shared skills. Go, Rust, and Python are set up through the desktop menu or a project's mise configuration.

Ghostty on Linux is not managed here. Preferences go in its existing config so it keeps its dynamic theme and keybindings.

## Update

```sh
./update.sh
./update.sh --skills   # also bump the skills submodule to its latest revision
```

On macOS, `./update.sh` refreshes Homebrew metadata, installs or upgrades dependencies from `Brewfile`, backs up conflicting managed files, re-links the managed Stow packages so newly added config files are applied, updates the global npm packages, and updates installed Rust toolchains. It leaves nvm and installed Python versions in place.

On Linux, `./update.sh` reapplies the repo's package list, pnpm pin, and Stow links. Running it migrates an existing Linux install to pnpm 12. System and tool upgrades go through `omarchy update`.

After `--skills`, the submodule bump shows as a pending change in this repository, ready to commit.

## AI tool launchers and Node (macOS)

The global npm packages install under the default nvm Node. Codex, Claude Code, OpenCode, and Pi run through launchers in `~/.local/share/ai-tools/bin`, written by `scripts/install-npm-globals.sh`, so they stay on that Node after `nvm use`. pnpm follows the active Node.

The launchers point at a specific Node version. Run `./update.sh` again after changing the nvm default.

Antigravity CLI (`agy`) is a native binary from the `antigravity-cli` cask in `Brewfile`. Homebrew updates it through `./update.sh`. Its built-in auto-updater is disabled, and it does not use `~/.local/share/ai-tools/bin`.

## Global agent instructions

[AGENTS.global.md](AGENTS.global.md) holds the instructions for every Claude Code, Codex, Pi, and Antigravity session. It turns on the `btav-mode` skill; say "drop btav-mode" to turn it off for a session.

The `agents` Stow package only holds symlinks to that file, one at the path each tool reads. Claude Code reads `~/.claude/CLAUDE.md`, not a global `AGENTS.md`. It imports the skill through the `@` line, and the other tools read the skill file when a session starts.

The shared skills must be installed for Claude, because every tool reads that copy. Nothing else in those tools' folders is managed, including settings, sessions, and credentials.

## pnpm pins

- macOS: pnpm stays on major version 11 (`scripts/install-npm-globals.sh`).
- Linux: `pnpm@12` in the personal mise config (`scripts/linux.sh`).

## Local overrides and backups

Machine-specific shell configuration goes in these files, which the repo never overwrites:

- `~/.zshenv.local` for environment variables, PATH entries, and secrets
- `~/.zshrc.local` for interactive aliases and prompt changes

On Linux, create them by hand when overrides are needed.

`~/.dotfiles-backup-<timestamp>` holds conflicting config backups made by `scripts/stow-sync.sh`. They accumulate and are never cleaned automatically.

After adding files to a Stow package on Linux, run `./scripts/stow-sync.sh --linux` from the repository root to apply the new links with conflict checks.

On macOS, re-link a single package from the repository root, for example Zsh:

```sh
stow --no-folding --target="$HOME" --restow zsh
```

## Editors

`EDITOR` and `VISUAL` default to `vim`; override them in `~/.zshenv.local`.

`e` in Zsh opens the current directory in Zed. It supports both `zed` and the Arch package's `zeditor` command.

## Checking changes

There is no test suite. Before handing back script changes, run:

```sh
printf '%s\n' install.sh update.sh scripts/*.sh | xargs -n1 bash -n
./install.sh --dry-run
```
