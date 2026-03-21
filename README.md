# dotfiles

Personal shell and terminal configuration for macOS. This repo holds the files I version and reuse across machines—not “project” configs in the application sense.

## What’s here

| File | Purpose |
|------|--------|
| [`.zshrc`](.zshrc) | [Oh My Zsh](https://ohmyz.sh/) (`agnoster`), plugins (`git`, `zsh-syntax-highlighting`, `zsh-autosuggestions`), then [Starship](https://starship.rs/) for the prompt. Also includes paths and hooks for local tools (e.g. [Laravel Herd](https://herd.laravel.com/) PHP/NVM, Homebrew PostgreSQL, and other entries in `PATH`). **Several paths are machine- and user-specific**—review and edit after cloning. |
| [`starship.toml`](starship.toml) | Starship prompt: Catppuccin Mocha palette, directory/git formatting, and custom segments. |
| [`ghostty.config`](ghostty.config) | [Ghostty](https://ghostty.org/) terminal: font (JetBrains Mono Nerd Font), transparency/blur, padding, macOS titlebar, splits/tabs, and `ctrl+space` key chord bindings. |
| [`cursor/settings.json`](cursor/settings.json) | [Cursor](https://cursor.com/) user settings (editor, terminal, workbench, extension options). Uses JSON with comments, same format as VS Code. |
| [`cursor/keybindings.json`](cursor/keybindings.json) | Cursor user keybindings. Starts as an empty array until you add overrides in the Keyboard Shortcuts UI (then merge or replace from `~/Library/Application Support/Cursor/User/keybindings.json` on macOS). |

## Prerequisites (if you copy this setup)

- **Zsh** with Oh My Zsh and the plugins referenced in `.zshrc`
- **Starship** (`starship init zsh` is already called at the end of `.zshrc`)
- **Ghostty** (optional), if you use `ghostty.config`
- **Cursor** (optional), if you use the `cursor/` files—install any extensions your `settings.json` references (themes, APC, ESLint, etc.)

## Using these files

Symlink or copy into the locations each tool expects, for example:

```bash
ln -sf "$(pwd)/.zshrc" ~/.zshrc
ln -sf "$(pwd)/starship.toml" ~/.config/starship.toml

# Cursor (macOS); on Linux use ~/.config/Cursor/User/
CURSOR_USER="$HOME/Library/Application Support/Cursor/User"
mkdir -p "$CURSOR_USER"
ln -sf "$(pwd)/cursor/settings.json" "$CURSOR_USER/settings.json"
ln -sf "$(pwd)/cursor/keybindings.json" "$CURSOR_USER/keybindings.json"
```

For Ghostty, place the contents as your install expects (commonly `~/.config/ghostty/config` on macOS—see [Ghostty’s config docs](https://ghostty.org/docs/config)).

If you use a **bare repo** with `git` and `--work-tree=$HOME`, the same files can live in `$HOME` while the Git metadata lives elsewhere; adjust to match how you manage dotfiles.
