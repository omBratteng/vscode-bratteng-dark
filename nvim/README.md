# Bratteng Dark for Neovim

A Neovim colorscheme converted from the VSCode **Bratteng Dark** theme — an
Atom One Dark derivative with a custom near-black background (`#1d1f20`).

Requires Neovim 0.8+ with `termguicolors` (enabled automatically) and a
true-color terminal. Treesitter and LSP semantic highlight groups are supported.

## Install

### lazy.nvim

```lua
{
  "omBratteng/vscode-bratteng-dark",
  lazy = false,
  priority = 1000,
  -- The plugin lives in the `nvim/` subdirectory of this repo.
  config = function()
    require("bratteng-dark").setup({
      transparent = false,
    })
    vim.cmd.colorscheme("bratteng-dark")
  end,
}
```

> Because the colorscheme lives under `nvim/`, add that directory to your
> runtimepath if your plugin manager does not detect it automatically:
>
> ```lua
> vim.opt.rtp:append(vim.fn.stdpath("data") .. "/lazy/vscode-bratteng-dark/nvim")
> ```

### packer.nvim

```lua
use({
  "omBratteng/vscode-bratteng-dark",
  rtp = "nvim",
  config = function()
    vim.cmd.colorscheme("bratteng-dark")
  end,
})
```

### vim-plug

```vim
Plug 'omBratteng/vscode-bratteng-dark', { 'rtp': 'nvim' }
```

Then in your `init.lua`:

```lua
vim.cmd.colorscheme("bratteng-dark")
```

### Manual

Copy the contents of the `nvim/` directory into a directory on your
`runtimepath` (e.g. `~/.config/nvim/`), so that you have
`colors/bratteng-dark.lua` and `lua/bratteng-dark/`.

## Usage

The simplest usage requires no `setup()` call:

```lua
vim.cmd.colorscheme("bratteng-dark")
```

To customize, call `setup()` before loading:

```lua
require("bratteng-dark").setup({
  transparent = false, -- use terminal background
  styles = {
    comments = { italic = true },
    keywords = {},
    functions = { italic = true },
    types = { italic = true },
  },
  -- Override highlight groups.
  on_highlights = {
    Comment = { fg = "#7f848e" },
    CursorLine = { bg = "#232629" },
  },
  -- Tweak the palette before highlights are built.
  on_colors = function(colors)
    -- colors.bg = "#000000"
  end,
})
vim.cmd.colorscheme("bratteng-dark")
```

## Palette

Access the raw palette (useful for statusline plugins):

```lua
local colors = require("bratteng-dark").colors()
```

| Role       | Color     |
| ---------- | --------- |
| Background | `#1d1f20` |
| Foreground | `#abb2bf` |
| Comment    | `#5c6370` |
| Red        | `#e06c75` |
| Green      | `#98c379` |
| Yellow     | `#e5c07b` |
| Orange     | `#d19a66` |
| Blue       | `#61afef` |
| Purple     | `#c678dd` |
| Cyan       | `#56b6c2` |

## lualine

```lua
require("lualine").setup({ options = { theme = "auto" } })
```

`theme = "auto"` derives colors from the active highlight groups, so it will
pick up Bratteng Dark automatically.
