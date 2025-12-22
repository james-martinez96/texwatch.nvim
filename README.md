# texwatch.nvim

Minimal Neovim plugin for hot-reloading LaTeX documents with Zathura

## Features

- Compiles LaTeX on save
- Uses `latexmk` in the background
- Zathura auto-reloads the PDF

## Requirements

- `latexmk`
- `zathura` with a PDF plugin

## Installation

### Lazy.nvim

```lua
{
    "james-martinez96/texwatch.nvim",
    config = true
}
```
### 🚀 How to Use

1. Open your `.tex` file.
2. Open the corresponding `.pdf` in Zathura:
```bash
    zathura myfile.pdf &
```
