# dotfiles

Personal shell and terminal configuration for macOS. This repo holds the files I version and reuse across machines—not “project” configs in the application sense.

## What’s here

| File | Purpose |
|------|--------|
| [`.zshrc`](.zshrc) | [Oh My Zsh](https://ohmyz.sh/) (`agnoster`), plugins (`git`, `zsh-syntax-highlighting`, `zsh-autosuggestions`), then [Starship](https://starship.rs/) for the prompt. Also includes paths and hooks for local tools (e.g. [Laravel Herd](https://herd.laravel.com/) PHP/NVM, Homebrew PostgreSQL, and other entries in `PATH`). **Several paths are machine- and user-specific**—review and edit after cloning. |
| [`starship.toml`](starship.toml) | Starship prompt: Catppuccin Mocha palette, directory/git formatting, and custom segments. |
| [`ghostty.config`](ghostty.config) | [Ghostty](https://ghostty.org/) terminal: font (JetBrains Mono Nerd Font), transparency/blur, padding, macOS titlebar, splits/tabs, and `ctrl+space` key chord bindings. |

## Prerequisites (if you copy this setup)

- **Zsh** with Oh My Zsh and the plugins referenced in `.zshrc`
- **Starship** (`starship init zsh` is already called at the end of `.zshrc`)
- **Ghostty** (optional), if you use `ghostty.config`

## Using these files

Symlink or copy into the locations each tool expects, for example:

```bash
ln -sf "$(pwd)/.zshrc" ~/.zshrc
ln -sf "$(pwd)/starship.toml" ~/.config/starship.toml
```

For Ghostty, place the contents as your install expects (commonly `~/.config/ghostty/config` on macOS—see [Ghostty’s config docs](https://ghostty.org/docs/config)).

If you use a **bare repo** with `git` and `--work-tree=$HOME`, the same files can live in `$HOME` while the Git metadata lives elsewhere; adjust to match how you manage dotfiles.
