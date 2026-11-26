# dotfiles

macOS (Apple Silicon) setup: Homebrew, Oh My Zsh, starship and asdf.

## Install on a new Mac

```sh
xcode-select --install   # provides git
git clone https://github.com/Robuske/dotfiles.git ~/dotfiles
~/dotfiles/install.sh
```

- The repo must live at `~/dotfiles`: `install.sh`, `homebrew/brew.env` and the Claude Code status line all point there.
- The first run asks for the git name and email that go into `~/.gitconfig.local`.
- `install.sh` is safe to rerun; it skips what is already installed and doesn't upgrade packages.

Then, by hand:

- Open a new terminal so the shell picks up the new config.
- Set the terminal font to **FiraCode Nerd Font**, or starship's symbols render as boxes.
- Point Claude Code's status line at the starship profile in `~/.claude/settings.json`:

  ```json
  "statusLine": {
    "type": "command",
    "command": "STARSHIP_CONFIG=$HOME/dotfiles/starship-claude.toml starship statusline claude-code"
  }
  ```

## What gets linked

| Source | Destination |
|---|---|
| `zsh/zshrc`, `zsh/zprofile` | `~/.zshrc`, `~/.zprofile` |
| `gitconfig` | `~/.gitconfig` |
| `gemrc` | `~/.gemrc` |
| `starship.toml` | `~/.config/starship.toml` |
| `homebrew/brew.env` | `~/.homebrew/brew.env` |
| `tool-versions`, `asdfrc` | `~/.tool-versions`, `~/.asdfrc` |

Existing files at those destinations are overwritten.
