# My Dotfiles

A portable development environment with Git, Zsh, Neovim, Tmux, fzf, and uv. The shell, editor, and tmux use your terminal's colors, so any light or dark theme works.

## Tools

Both setup scripts install these tools and their configurations:

| Tool | Purpose |
| :--- | :--- |
| Git | Version control |
| Zsh + Zim + Pure | Interactive shell, completion, and prompt |
| Neovim | Editing, file navigation, and Git integration |
| Tmux | Persistent sessions and terminal panes |
| fzf | Fuzzy history and file search |
| uv / uvx | Python versions, project environments, and command-line tools |

## Setup

### macOS

1. Install [Ghostty](https://ghostty.org/) or [iTerm2](https://iterm2.com/).
2. Run the setup script:
   ```bash
   ./setup_macos.sh
   ```
3. In Ghostty, reload the configuration with `Cmd + Shift + ,`, or restart Ghostty.

**Ghostty:** setup installs `configs/ghostty/config.ghostty` as `~/Library/Application Support/com.mitchellh.ghostty/config.ghostty`, backing up any existing file. It makes the left Option key act as Alt for the tmux shortcuts below. Rerunning setup replaces this file, so make lasting changes, such as a font or theme, in the repository.

**iTerm2:** in **Profiles > Keys**, set **Left Option Key** to `Esc+`. Choose a Nerd Font if icons are missing, and set **Unicode Normalization Form** to NFC.

Setup also turns off the macOS accent menu that appears when you hold a key, so held keys repeat in Neovim.

### Linux / WSL

For Ubuntu, WSL, and shared servers. The script configures only the current user.

```bash
./setup_linux.sh
```

- It asks before installing missing packages with `sudo apt`.
- It asks before changing your login shell with `sudo chsh`. When that isn't possible, for example for accounts not listed in `/etc/passwd`, it offers to start Zsh automatically when you log in over SSH instead.
- If the system Neovim is older than 0.10, it installs a current Neovim under `~/.local`.
- If uv is missing, it installs uv in `~/.local/bin` without `sudo`.

Fonts are drawn by your local terminal, so nothing needs to be installed on the server. Run `exec zsh -l` to start Zsh right away.

### Updating

Pull the latest changes and rerun the setup script. Any installed file that changed is backed up with a `.bak.<timestamp>` suffix before it is replaced. Then open a new terminal.

## Appearance

- **Font:** Ghostty's default font already includes the icons used by Neovim and the prompt, so leave `font-family` unset. In other terminals, use a font with Nerd Font icons.
- **Colors:** choose any theme in your terminal. Neovim runs with `termguicolors` off and uses the terminal's palette, as do tmux and the Pure prompt. If Neovim picks the wrong light or dark background, run `:set background=light` or `:set background=dark`.

## Python projects with uv

Setup installs uv but no Python version; each project chooses its own.

```bash
uv init --python 3.12 my-project
cd my-project
uv add requests
uv add --dev ruff
uv run ruff check .
```

uv downloads the requested Python version if needed and manages the project's `.venv`. Commit `pyproject.toml`, `.python-version`, and `uv.lock`, but not `.venv`. In an existing project, run `uv sync --locked`, then `uv run <command>`. For a tool outside any project, use `uvx`, for example `uvx ruff check .`. See [Working on projects](https://docs.astral.sh/uv/guides/projects/).

To update uv, run `brew upgrade uv` on macOS, or `uv self update` on Linux if setup installed it.

## Zsh

- **Zim:** setup installs [Zim](https://github.com/zimfw/zimfw) and copies the module list from `configs/zsh/zimrc` to `~/.zimrc`. Run `zimfw update` to update modules and `zimfw upgrade` to upgrade Zim itself.
- **SSH agent (macOS):** local shells use Keeper's SSH agent when it is running. Turn the agent on in Keeper, keep the vault unlocked, and check it with `ssh-add -l`. SSH sessions into the Mac keep their forwarded agent.

## Shortcuts

### Tmux (prefix: `Ctrl + b`)

| Action | Shortcut |
| :--- | :--- |
| Split side by side | `Prefix + v` or `Prefix + \|` |
| Split top and bottom | `Prefix + s` or `Prefix + -` |
| Move between panes | `Alt + h/j/k/l` |
| Go to window 1–9 | `Alt + 1` … `Alt + 9` |
| Go to window 10 | `Alt + 0` |
| Resize pane by 5 cells | `Prefix + Shift + H/J/K/L` |
| Reload configuration | `Prefix + r` |

### Neovim (leader: `Space`)

| Action | Shortcut |
| :--- | :--- |
| Leave insert mode | `jj` |
| Toggle file tree | `Ctrl + n` |
| Jump to a two-character match (Sneak) | `s` + two characters |
| Jump to a word (EasyMotion) | `<Space><Space>w` |
| Jump to a search match (EasyMotion) | `<Space><Space>s` |

### File tree (nvim-tree)

| Action | Shortcut |
| :--- | :--- |
| Create / delete / rename | `a` / `d` / `r` |
| Cut / open | `x` / `Enter` |

### Zsh

| Action | Shortcut |
| :--- | :--- |
| Fuzzy history search | `Ctrl + r` |
| Search history starting with what you typed | `Up` / `Down` |
| Fuzzy file search (inserts the path) | `Ctrl + t` |
| Delete back to the start of the line | `Cmd + Backspace` or `Ctrl + u` |
| Delete the previous path segment | `Option + Backspace` |

## Repository layout

- `configs/ghostty/`: Ghostty configuration (macOS).
- `configs/nvim/`: Neovim configuration.
- `configs/tmux/`: Tmux configuration and status bar.
- `configs/zsh/`: Zsh configuration and Zim module list.
- `scripts/setup_zim.sh`: Zim install helpers shared by both setup scripts.
- `setup_macos.sh`: macOS setup.
- `setup_linux.sh`: Ubuntu / WSL setup.
