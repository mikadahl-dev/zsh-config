# zsh-config

My `~/.zshrc`: Oh My Zsh with the Powerlevel10k theme, autosuggestions and syntax highlighting, `lsd` instead of `ls`, and a compact `fastfetch` greeting that is shown only in the first interactive terminal of a session.

## What it sets up

- **Prompt:** Powerlevel10k with instant prompt; the personal prompt layout lives in `~/.p10k.zsh` (not part of this repo).
- **Plugins:** `git`, `zsh-autosuggestions`, `zsh-syntax-highlighting`.
- **Aliases:** `ls` → `lsd`, plus `l`, `la`, `lla`, `lt` (tree view).
- **Greeting:** `fastfetch` with `~/.config/fastfetch/config-compact.jsonc`, skipped when another zsh is already running on a terminal.
- **Toolchains on `PATH`:** nvm, bun, `~/.local/bin`, spicetify, opencode. Lines for tools you don't use can simply be deleted.

## Install

```sh
cp ~/.zshrc ~/.zshrc.backup 2>/dev/null
ln -s "$PWD/.zshrc" ~/.zshrc   # or: cp .zshrc ~/.zshrc
```

Requirements: zsh, [Oh My Zsh](https://ohmyz.sh), [powerlevel10k](https://github.com/romkatv/powerlevel10k), [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions), [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting), [lsd](https://github.com/lsd-rs/lsd), [fastfetch](https://github.com/fastfetch-cli/fastfetch).

The rest of my desktop setup (niri, Waybar, Quickshell) is in [dotfiles](https://github.com/mikadahl-dev/dotfiles).

## License

MIT, see [LICENSE](LICENSE).
