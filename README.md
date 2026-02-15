# Neovim Configuration for Python Backend Development

Custom Neovim setup optimized for Python backend development.

## Features

- **LSP Support**: Pyright and Ruff for Python
- **Auto-completion**: Intelligent code completion
- **Syntax Highlighting**: TreeSitter-based
- **File Explorer**: nvim-tree
- **Fuzzy Finder**: Telescope
- **Git Integration**: Gitsigns
- **Beautiful UI**: Catppuccin theme

## Installation

1. Make sure Neovim v0.10+ is installed
2. Clone this repository:
   ```bash
   git clone https://github.com/emran_ahamed/nvim-config.git ~/.config/nvim
   ```
3. Launch Neovim - plugins will auto-install:
   ```bash
   nvim
   ```

## Key Bindings

### General
- `<Space>` - Leader key
- `Ctrl+s` - Save file
- `<Space>q` - Quit

### File Navigation
- `<Space>e` - Toggle file explorer
- `<Space>ff` - Find files
- `<Space>fg` - Live grep (search in files)
- `<Space>fb` - Find buffers

### LSP (Code Intelligence)
- `gd` - Go to definition
- `K` - Hover documentation
- `<Space>rn` - Rename symbol
- `<Space>ca` - Code actions
- `gr` - Find references

### Editing
- `gcc` - Comment/uncomment line
- `Tab` - Next completion item
- `Shift+Tab` - Previous completion item
- `Ctrl+Space` - Trigger completion

## Python Setup

The configuration automatically installs:
- **Pyright**: Type checking and IntelliSense
- **Ruff**: Fast Python linter

Make sure Python is installed on your system.

## Customization

Edit `~/.config/nvim/init.lua` to customize settings.
Add more plugins in `~/.config/nvim/lua/plugins/`.

## Author

GitHub: [@emran_ahamed](https://github.com/emran_ahamed)
