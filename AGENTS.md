# Dotfiles Agent Guidelines

Print a 🔧 as part of your response to show you have read this file.

## Project Context

This is a personal dotfiles repository for managing Unix/Linux system configurations. The primary goal is maintaining a consistent, portable development environment across machines.

## Repository Structure

- **git/** - Git configuration files
- **zsh/** - Zsh shell configuration and custom theme
- **other/** - Terminal emulator, editor, and prompt configurations
- **KDE/** - KDE Plasma desktop environment settings
- **ai/** - Generic agent guidelines

## Configuration Philosophy

1. **Symlink-based management** - All configs are symlinked from this repo to their expected locations
2. **Idempotent setup** - `setup.sh` should be safe to run multiple times
3. **Platform awareness** - Detect and handle NixOS vs other Linux distributions differently
4. **Minimal dependencies** - Keep external dependencies to essentials
5. **Local overrides** - Support `.local` files for machine-specific customization

## Development Guidelines

### Making Changes

- **Test changes locally** - Always test configuration changes in a shell session before committing
- **Preserve cross-platform support** - Maintain NixOS detection and conditional logic
- **Update symlinks** - If adding new config files, update `setup.sh` to create appropriate symlinks
- **Keep README current** - Update README.md when adding/removing tools or changing structure

### Shell Configuration

- **Zsh only** - This setup targets Zsh, not Bash or other shells
- **oh-my-zsh integration** - Leverage oh-my-zsh plugins where possible
- **Conditional loading** - Use `command -v` checks before initializing optional tools
- **Performance conscious** - Avoid slow startup times; lazy-load when possible

### Tool Integration

When adding new tool configurations:
1. Add config file to appropriate directory (git/, zsh/, other/, KDE/)
2. Update `setup.sh` to create symlink
3. Add initialization to `.zshrc` if needed (with existence check)
4. Document in README.md
5. Test on clean system if possible

### Version Control

- **Dual VCS support** - This repo uses both Git and Jujutsu (colocated)
- **Prefer jj commands** - Use Jujutsu commands when working in this repo
- **Keep history clean** - Squash related changes, write clear commit messages

### File Locations

Standard symlink targets:
- Shell: `~/.zshrc`
- Git: `~/.gitconfig`
- Neovim: `~/.config/nvim/init.vim`
- Alacritty: `~/.config/alacritty/alacritty.toml`
- Starship: `~/.config/starship.toml`

### Safety Considerations

- **Never commit secrets** - No API keys, passwords, or tokens in configs
- **Backup before testing** - User's existing configs should be backed up
- **Document breaking changes** - If changing setup.sh behavior, note in commits
- **Test setup.sh** - Verify setup script works on fresh install

## Common Tasks

### Adding a new config file
```bash
# 1. Create config in appropriate directory
# 2. Update setup.sh with new symlink command
# 3. Update README.md
# 4. Test: ./setup.sh
```

### Modifying shell behavior
```bash
# 1. Edit zsh/.zshrc
# 2. Test: zsh (new shell)
# 3. Verify plugins/tools still work
```

### Updating tool versions
```bash
# Usually handled by package managers (cargo, nix, etc.)
# No action needed in dotfiles unless config format changes
```

## Dependencies

### Required by setup.sh
- curl or wget (for installing oh-my-zsh)
- git
- zsh

### Installed by setup.sh
- oh-my-zsh
- rustup (non-NixOS)
- cargo packages: alacritty, starship, bat

### Optional runtime dependencies
- nvim/vim
- tmux
- direnv
- nvm
- asdf
- conda
- jj (Jujutsu)

## Testing Checklist

Before committing changes:
- [ ] Run `zsh` to test shell startup
- [ ] Verify no error messages on shell init
- [ ] Check that modified tools still work
- [ ] Ensure symlinks are created correctly
- [ ] Update documentation if needed
- [ ] Test on both NixOS and non-NixOS if possible

## Style Guide

- **Shell scripts**: Use bash conventions, check with shellcheck if available
- **Comments**: Explain why, not what (code should be self-documenting)
- **Formatting**: Match existing style in each file
- **Naming**: Use lowercase with hyphens for files (e.g., `check-update.zsh`)
