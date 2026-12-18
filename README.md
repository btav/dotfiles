# dotfiles

btav's dotfiles for macOS and Linux (Omarchy).

### Install

```sh
git clone --recurse-submodules https://github.com/btav/dotfiles.git
cd dotfiles
./install.sh
```

Run `./install.sh --dry-run` to preview the changes first.

### Update

```sh
./update.sh
```

### Machine-specific overrides

Put machine-specific shell configuration in `~/.zshenv.local` and `~/.zshrc.local`. The repo never overwrites these files.

See [AGENTS.md](AGENTS.md) for the full details.
