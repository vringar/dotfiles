# Dotfiles

Personal configuration files for a modern Unix/Linux development environment, optimized for productivity with Zsh, Neovim, and contemporary development tools.

## Features

- **Modern shell setup** with Zsh, oh-my-zsh, and Starship prompt
- **Dual version control** support (Git + Jujutsu)
- **Terminal environment** configured with Alacritty, Neovim, and tmux
- **Development tools** integration: Rust, Python, Nix, Docker, and more
- **Automatic updates** notification system
- **Symlink-based** installation for easy management

## Quick Start

```bash
git clone <repository-url> ~/dotfiles
cd ~/dotfiles
./setup.sh
```

The setup script will:
- Install oh-my-zsh (if not present)
- Install Rust toolchain via rustup (non-NixOS systems)
- Install essential tools: Alacritty, Starship, bat
- Create symlinks for all configuration files
- Enable SSH agent service (non-NixOS systems)

## Directory Structure

```
dotfiles/
├── git/              # Git configuration
├── zsh/              # Zsh shell and custom theme
├── other/            # Alacritty, Starship, Vim/Neovim configs
├── KDE/              # KDE Plasma environment variables
├── ai/               # Generic agent guidelines
└── AGENTS.md         # Project-specific AI agent guidelines
```

## Included Configurations

### Shell Environment
- **Zsh** (`zsh/.zshrc`) - Complete shell configuration with oh-my-zsh plugins
- **Custom theme** (`zsh/vringar.zsh-theme`) - Minimal prompt design
- **Starship** (`other/starship.toml`) - Custom prompt with Jujutsu integration
- **Update checker** (`check-update.zsh`) - Automatic update notifications

### Development Tools
- **Git** (`git/.gitconfig`) - Delta pager, GPG signing, conflict resolution, Git LFS
- **Vim/Neovim** (`other/.vimrc`) - Full-featured configuration
- **Alacritty** (`other/alacritty.toml`) - Terminal emulator with custom colors

### Integrated Tools
- Rust (cargo, rustup)
- Python (conda support)
- Node.js (nvm)
- Nix package manager
- Haskell (GHCup, Cabal)
- Docker & Docker Compose
- Terraform
- Tmux
- Direnv
- ASDF version manager

## Requirements

- Zsh shell
- Git
- Internet connection (for installing dependencies)

### Optional
- NixOS (automatically detected for platform-specific configuration)
- Jujutsu version control
- KDE Plasma desktop environment

## Configuration Symlinks

The setup script creates the following symlinks:

| Source | Target |
|--------|--------|
| `git/.gitconfig` | `~/.gitconfig` |
| `zsh/.zshrc` | `~/.zshrc` |
| `other/.vimrc` | `~/.config/nvim/init.vim` |
| `other/starship.toml` | `~/.config/starship.toml` |
| `other/alacritty/alacritty.toml` | `~/.config/alacritty/alacritty.toml` |
| `AGENTS.md` | `~/.config/opencode/AGENTS.md` |
| `AGENTS.md` | `~/.junie/AGENTS.md` |

## Platform Support

- Primary: Linux (tested on Fedora/Manjaro-based distributions)
- NixOS: Special handling with conditional logic
- KDE Plasma: Desktop environment integration

## Updates

The dotfiles include an automatic update checker that runs once per shell session. When updates are available, you'll see a notification:

```
Dotfiles are out of date. Please update.
```

To update:
```bash
cd ~/dotfiles
git pull  # or: jj git fetch && jj rebase
```

## Customization

For local overrides without modifying tracked files, create:
- `~/.zshrc.local` - Additional Zsh configuration

## Key Features

### Version Control
- Git with delta diff viewer for beautiful diffs
- Jujutsu (jj) colocated repository support
- GPG signing using SSH keys
- Git LFS support
- Automatic conflict resolution strategies

### Shell
- Oh-my-zsh plugins: tmux, git, python, rust, nix-shell, asdf
- Starship prompt with custom Jujutsu status module
- Automatic tool initialization (direnv, nvm, conda, asdf)
- PATH management for multiple package managers

### Terminal
- Alacritty with JetBrains Mono Nerd Font
- Custom color scheme with 90% opacity
- Extensive Vim/Neovim configuration
- Tmux integration

## License

Personal configuration files - use at your own discretion.
