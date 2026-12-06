# Neovim on Arch Linux --- Evangelion / NERV Setup Guide

A practical installation and configuration guide for the Neovim
environment built during this setup.

This guide covers:

-   Neovim installation on Arch Linux
-   Lazy.nvim plugin manager
-   Evangelion.nvim colorscheme with custom EVA-01 accents
-   Lualine statusline
-   Telescope fuzzy finder
-   Nvim-tree file explorer
-   Blink.cmp autocompletion
-   Bufferline for multiple open files
-   Split-window navigation
-   Alpha-nvim startup dashboard using the Evangelion ASCII logo
-   Troubleshooting and verification

> **Scope:** This documents the configuration created in this
> conversation. It is a lightweight Neovim setup, not a complete IDE
> yet. Full language-aware completion requires language servers (LSP),
> which are not included in the core installation below.

------------------------------------------------------------------------

## 1. Requirements

On Arch Linux, install Neovim and the tools used by the configuration:

``` bash
sudo pacman -Syu neovim
sudo pacman -S --needed git base-devel ripgrep fd make gcc
```

Check Neovim:

``` bash
nvim --version
```

The setup was performed with Neovim `0.12.7`.

### Zsh note

If pasting shell blocks that contain comment lines beginning with `#`
causes:

``` text
zsh: command not found: #
```

enable interactive comments:

``` bash
setopt interactivecomments
```

To make this permanent:

``` bash
echo 'setopt interactivecomments' >> ~/.zshrc
```

------------------------------------------------------------------------

## 2. Configuration layout

The configuration uses this structure:

``` text
~/.config/nvim/
├── init.lua
├── backup/
│   ├── init.lua.before-dashboard
│   └── evangelion.lua.bak
└── lua/
    ├── config/
    │   └── lazy.lua
    └── plugins/
        ├── evangelion.lua
        ├── lualine.lua
        ├── telescope.lua
        ├── nvim-tree.lua
        ├── blink.lua
        ├── bufferline.lua
        └── alpha.lua
```

Create the directories:

``` bash
mkdir -p ~/.config/nvim/lua/config
mkdir -p ~/.config/nvim/lua/plugins
mkdir -p ~/.config/nvim/backup
```

Back up existing files before replacing them:

``` bash
cp ~/.config/nvim/init.lua \
  ~/.config/nvim/backup/init.lua.backup 2>/dev/null || true

cp ~/.config/nvim/lua/plugins/evangelion.lua \
  ~/.config/nvim/backup/evangelion.lua.bak 2>/dev/null || true
```

------------------------------------------------------------------------

## 3. Install and configure Lazy.nvim

Create `~/.config/nvim/lua/config/lazy.lua`:

``` lua
local lazypath = vim.fn.stdpath("data") .. "/lazy/lazy.nvim"

if not vim.uv.fs_stat(lazypath) then
  vim.fn.system({
    "git",
    "clone",
    "--filter=blob:none",
    "--branch=stable",
    "https://github.com/folke/lazy.nvim.git",
    lazypath,
  })
end

vim.opt.rtp:prepend(lazypath)

require("lazy").setup({
  spec = {
    { import = "plugins" },
  },
  install = {
    colorscheme = { "habamax" },
  },
  checker = {
    enabled = true,
  },
})
```

Lazy.nvim automatically discovers plugin specifications in
`lua/plugins/`.

------------------------------------------------------------------------

## 4. Main Neovim configuration

Create or replace `~/.config/nvim/init.lua` with:

``` lua
-- Leader keys
vim.g.mapleader = " "
vim.g.maplocalleader = "\\"

-- Disable netrw; Nvim-tree is used as the file explorer
vim.g.loaded_netrw = 1
vim.g.loaded_netrwPlugin = 1

-- Editor options
vim.opt.number = true
vim.opt.relativenumber = true
vim.opt.termguicolors = true
vim.opt.signcolumn = "yes"
vim.opt.cursorline = true
vim.opt.expandtab = true
vim.opt.shiftwidth = 2
vim.opt.tabstop = 2
vim.opt.mouse = "a"
vim.opt.clipboard = "unnamedplus"
vim.opt.splitright = true
vim.opt.splitbelow = true

-- IMPORTANT:
-- Load Lazy before defining plugin-dependent mappings.
require("config.lazy")

-- Telescope mappings
vim.keymap.set("n", "<leader>ff", function()
  require("telescope.builtin").find_files()
end, { desc = "Find files" })

vim.keymap.set("n", "<leader>fg", function()
  require("telescope.builtin").live_grep()
end, { desc = "Live grep" })

vim.keymap.set("n", "<leader>fb", function()
  require("telescope.builtin").buffers()
end, { desc = "Find buffers" })

vim.keymap.set("n", "<leader>fh", function()
  require("telescope.builtin").help_tags()
end, { desc = "Help tags" })

-- Nvim-tree
vim.keymap.set("n", "<leader>e", "<cmd>NvimTreeToggle<CR>",
  { desc = "Toggle file explorer" })

-- Save and quit
vim.keymap.set("n", "<leader>w", "<cmd>write<CR>",
  { desc = "Save file" })

vim.keymap.set("n", "<leader>q", "<cmd>quit<CR>",
  { desc = "Quit" })

-- Buffer navigation (Bufferline)
vim.keymap.set("n", "<Tab>", "<cmd>BufferLineCycleNext<CR>",
  { desc = "Next file" })

vim.keymap.set("n", "<S-Tab>", "<cmd>BufferLineCyclePrev<CR>",
  { desc = "Previous file" })

vim.keymap.set("n", "<leader>1", "<cmd>BufferLineGoToBuffer 1<CR>",
  { desc = "Go to buffer 1" })

vim.keymap.set("n", "<leader>2", "<cmd>BufferLineGoToBuffer 2<CR>",
  { desc = "Go to buffer 2" })

vim.keymap.set("n", "<leader>3", "<cmd>BufferLineGoToBuffer 3<CR>",
  { desc = "Go to buffer 3" })

vim.keymap.set("n", "<leader>4", "<cmd>BufferLineGoToBuffer 4<CR>",
  { desc = "Go to buffer 4" })

vim.keymap.set("n", "<leader>bd", "<cmd>bdelete<CR>",
  { desc = "Close current buffer" })

vim.keymap.set("n", "<leader>bo", "<cmd>BufferLineCloseOthers<CR>",
  { desc = "Close other buffers" })
```

### Why Lazy must load before Telescope mappings

An earlier configuration tried to run:

``` lua
local builtin = require("telescope.builtin")
```

before Lazy.nvim initialized plugins. That caused:

``` text
module 'telescope.builtin' not found
```

The final configuration loads Lazy first and uses function-based
mappings that require Telescope when invoked. This avoids that
startup-order problem.

------------------------------------------------------------------------

## 5. Evangelion.nvim colorscheme

Create `~/.config/nvim/lua/plugins/evangelion.lua`:

``` lua
return {
  {
    "xero/evangelion.nvim",
    lazy = false,
    priority = 1000,

    opts = {
      transparent = false,

      overrides = {
        -- Main editor
        Normal = { fg = "#E6D9F2", bg = "#17111F" },
        NormalFloat = { fg = "#E6D9F2", bg = "#21172B" },
        FloatBorder = { fg = "#D98BDB", bg = "#21172B" },

        -- Cursor and selection
        CursorLine = { bg = "#241A31" },
        CursorLineNr = { fg = "#B8E986", bold = true },
        LineNr = { fg = "#766783" },
        Visual = { bg = "#49305F" },
        Search = { fg = "#17111F", bg = "#B8E986", bold = true },
        IncSearch = { fg = "#17111F", bg = "#D98BDB", bold = true },

        -- Syntax
        Comment = { fg = "#A99AB8", italic = true },
        String = { fg = "#B8E986" },
        Function = { fg = "#7FE0D0", bold = true },
        Keyword = { fg = "#D98BDB", bold = true },
        Type = { fg = "#7FE0D0" },
        Constant = { fg = "#F0B6D5" },
        Identifier = { fg = "#D7C3F2" },
        Special = { fg = "#B8E986" },

        -- Popup menu
        Pmenu = { fg = "#E6D9F2", bg = "#21172B" },
        PmenuSel = { fg = "#17111F", bg = "#B8E986", bold = true },
        PmenuSbar = { bg = "#342044" },
        PmenuThumb = { bg = "#D98BDB" },

        -- Statusline and tabs
        StatusLine = { fg = "#E6D9F2", bg = "#21172B" },
        StatusLineNC = { fg = "#766783", bg = "#17111F" },
        TabLine = { fg = "#A99AB8", bg = "#21172B" },
        TabLineSel = { fg = "#B8E986", bg = "#342044", bold = true },

        -- Diagnostics
        DiagnosticError = { fg = "#FF668C" },
        DiagnosticWarn = { fg = "#F0B66D" },
        DiagnosticInfo = { fg = "#7FE0D0" },
        DiagnosticHint = { fg = "#D98BDB" },
      },
    },

    config = function(_, opts)
      require("evangelion").setup(opts)
      vim.cmd.colorscheme("evangelion")
    end,
  },
}
```

The palette used for custom highlights:

  Color           Hex         Purpose
  --------------- ----------- ---------------------------
  Deep purple     `#17111F`   Main background
  Purple          `#21172B`   Floating windows
  EVA green       `#B8E986`   Main accent
  Neon magenta    `#D98BDB`   Keywords and highlights
  Cyber cyan      `#7FE0D0`   Functions and information
  Soft lavender   `#E6D9F2`   Main foreground

The theme repository is
[xero/evangelion.nvim](https://github.com/xero/evangelion.nvim).

------------------------------------------------------------------------

## 6. Lualine statusline

Create `~/.config/nvim/lua/plugins/lualine.lua`:

``` lua
return {
  {
    "nvim-lualine/lualine.nvim",
    event = "VeryLazy",
    dependencies = {
      "nvim-tree/nvim-web-devicons",
    },
    opts = {
      options = {
        theme = "evangelion",
        globalstatus = true,
        icons_enabled = true,
        component_separators = { left = "│", right = "│" },
        section_separators = { left = "", right = "" },
        disabled_filetypes = {
          statusline = { "NvimTree" },
        },
      },
      sections = {
        lualine_a = { "mode" },
        lualine_b = { "branch", "diff", "diagnostics" },
        lualine_c = {
          {
            "filename",
            path = 1,
            symbols = {
              modified = " ●",
              readonly = " ",
              unnamed = "[No Name]",
            },
          },
        },
        lualine_x = { "encoding", "fileformat", "filetype" },
        lualine_y = { "progress" },
        lualine_z = { "location" },
      },
    },
  },
}
```

Lualine displays the current mode, Git branch, diagnostics, filename,
file type, progress, and cursor location.

------------------------------------------------------------------------

## 7. Telescope fuzzy finder

Create `~/.config/nvim/lua/plugins/telescope.lua`:

``` lua
return {
  {
    "nvim-telescope/telescope.nvim",
    version = "*",
    dependencies = {
      "nvim-lua/plenary.nvim",
      "nvim-tree/nvim-web-devicons",
    },
    cmd = "Telescope",
    opts = {
      defaults = {
        prompt_prefix = "  ",
        selection_caret = "❯ ",
        path_display = { "smart" },
        sorting_strategy = "ascending",
        layout_config = {
          horizontal = {
            preview_width = 0.55,
          },
          width = 0.90,
          height = 0.85,
        },
      },
    },
  },
}
```

Telescope provides fuzzy file finding, text search, buffer selection,
and help search.

------------------------------------------------------------------------

## 8. Nvim-tree file explorer

Create `~/.config/nvim/lua/plugins/nvim-tree.lua`:

``` lua
return {
  {
    "nvim-tree/nvim-tree.lua",
    dependencies = {
      "nvim-tree/nvim-web-devicons",
    },
    cmd = {
      "NvimTreeToggle",
      "NvimTreeFocus",
      "NvimTreeOpen",
    },
    opts = {
      view = {
        width = 32,
        side = "left",
      },
      renderer = {
        group_empty = true,
        highlight_git = true,
        icons = {
          show = {
            file = true,
            folder = true,
            git = true,
          },
        },
      },
      filters = {
        dotfiles = false,
      },
      git = {
        enable = true,
      },
    },
  },
}
```

Open or close the explorer with `Space + e`.

------------------------------------------------------------------------

## 9. Blink.cmp autocompletion

Create `~/.config/nvim/lua/plugins/blink.lua`:

``` lua
return {
  {
    "saghen/blink.cmp",
    version = "1.*",
    dependencies = {
      "rafamadriz/friendly-snippets",
    },
    opts = {
      keymap = {
        preset = "default",

        ["<C-space>"] = {
          "show",
          "show_documentation",
          "hide_documentation",
        },

        ["<C-n>"] = { "select_next" },
        ["<C-p>"] = { "select_prev" },
        ["<C-y>"] = { "accept" },
        ["<C-e>"] = { "hide" },
      },

      appearance = {
        nerd_font_variant = "mono",
      },

      completion = {
        documentation = {
          auto_show = true,
          auto_show_delay_ms = 300,
        },
        menu = {
          border = "rounded",
        },
        list = {
          selection = {
            preselect = true,
            auto_insert = false,
          },
        },
      },

      signature = {
        enabled = true,
      },

      sources = {
        default = {
          "lsp",
          "path",
          "snippets",
          "buffer",
        },
      },

      fuzzy = {
        implementation = "prefer_rust_with_warning",
      },
    },
  },
}
```

### Completion shortcuts

  Shortcut         Action
  ---------------- ----------------------
  `Ctrl + Space`   Show completion menu
  `Ctrl + n`       Next suggestion
  `Ctrl + p`       Previous suggestion
  `Ctrl + y`       Accept suggestion
  `Ctrl + e`       Hide completion menu

**Important:** Use `Ctrl + Space` in Insert Mode. Buffer, path, and
snippet suggestions can work without an LSP server. Full language-aware
completion requires an LSP server.

------------------------------------------------------------------------

## 10. Bufferline --- multiple open files

Create `~/.config/nvim/lua/plugins/bufferline.lua`:

``` lua
return {
  {
    "akinsho/bufferline.nvim",
    version = "*",
    dependencies = {
      "nvim-tree/nvim-web-devicons",
    },
    event = "VeryLazy",
    opts = {
      options = {
        mode = "buffers",
        numbers = "ordinal",
        diagnostics = "nvim_lsp",
        separator_style = "slant",
        always_show_bufferline = true,
        show_buffer_close_icons = true,
        show_close_icon = false,
        color_icons = true,
        offsets = {
          {
            filetype = "NvimTree",
            text = "EXPLORER",
            highlight = "Directory",
            separator = true,
          },
        },
      },
    },
  },
}
```

Bufferline displays open buffers as tabs along the top of the editor.

### Buffer shortcuts

  Shortcut        Action
  --------------- ----------------------
  `Tab`           Next buffer
  `Shift + Tab`   Previous buffer
  `Space + 1`     Go to buffer 1
  `Space + 2`     Go to buffer 2
  `Space + 3`     Go to buffer 3
  `Space + 4`     Go to buffer 4
  `Space + bd`    Close current buffer
  `Space + bo`    Close other buffers

A buffer is an open file in Neovim. Bufferline shows open buffers; it is
separate from Neovim's split windows.

------------------------------------------------------------------------

## 11. Alpha-nvim --- NERV startup dashboard

The dashboard appears when Neovim starts without a filename argument.

Create `~/.config/nvim/lua/plugins/alpha.lua`:

``` lua
return {
  {
    "goolord/alpha-nvim",
    dependencies = {
      "nvim-tree/nvim-web-devicons",
    },
    lazy = false,
    config = function()
      local alpha = require("alpha")
      local dashboard = require("alpha.themes.dashboard")

      dashboard.section.header.val = {
        [[              _            ____]],
        [[ x@xero.style : \           |   \    .]],
        [[              |  \ .        |    :   |\            /\]],
        [[           .  |   :|\__     |    |   | \          /  \]],
        [[    .      |\ |   |! \ \    |    |   | |\        /   /]],
        [[   "-._____ | \:   ||\ \ \   |    |   | | \      /   /]],
        [[    \_      "-_|  |\  || \ \/   |    |   | |\____/  _/-. /\]],
        [[      "-_   ____:  |_\ ||  \/  ___\  __  _//  | |  ___ \---" /]],
        [[         \  \   |  _____,  /___\___\/ / /   \_! |  // _/  / /]],
        [[     ___\_ \__|  |    | __. _/____ / /     /  > // /    \/]],
        [[   //_________|  /    |/  |/  \__// /     /  /_/ \/]],
        [[              | /     |   :      | /     /__/]],
        [[              |/                 |/   E V A N G E L I O N]],
      }

      dashboard.section.header.opts.hl = "EVAHeader"

      dashboard.section.buttons.val = {
        dashboard.button("f", "󰈞  Find files", ":Telescope find_files<CR>"),
        dashboard.button("r", "󰄉  Recent files", ":Telescope oldfiles<CR>"),
        dashboard.button("n", "󰝒  New file", ":ene | startinsert<CR>"),
        dashboard.button("e", "󰙅  File explorer", ":NvimTreeToggle<CR>"),
        dashboard.button("g", "󰱼  Search text", ":Telescope live_grep<CR>"),
        dashboard.button("q", "󰗼  Quit Neovim", ":qa<CR>"),
      }

      dashboard.section.buttons.opts.hl = "EVAButtons"

      dashboard.section.footer.val = {
        "",
        "WELCOME TO NERV TERMINAL",
        "GOD'S IN HIS HEAVEN. ALL'S RIGHT WITH THE WORLD.",
      }

      dashboard.section.footer.opts.hl = "EVAFooter"

      dashboard.config.layout = {
        { type = "padding", val = 2 },
        dashboard.section.header,
        { type = "padding", val = 2 },
        dashboard.section.buttons,
        { type = "padding", val = 1 },
        dashboard.section.footer,
      }

      vim.api.nvim_set_hl(0, "EVAHeader", {
        fg = "#B8E986",
        bold = true,
      })

      vim.api.nvim_set_hl(0, "EVAButtons", {
        fg = "#D98BDB",
      })

      vim.api.nvim_set_hl(0, "EVAFooter", {
        fg = "#7FE0D0",
        italic = true,
      })

      alpha.setup(dashboard.config)
    end,
  },
}
```

The ASCII artwork is based on the logo comments in the uploaded
`init.lua` file from the user.

### Dashboard shortcuts

  Key   Action
  ----- ---------------
  `f`   Find files
  `r`   Recent files
  `n`   New file
  `e`   File explorer
  `g`   Search text
  `q`   Quit Neovim

The dashboard is for launching Neovim without a file argument:

``` bash
nvim
```

Opening a specific file bypasses the dashboard:

``` bash
nvim init.lua
```

------------------------------------------------------------------------

## 12. Install and synchronize plugins

After creating the plugin files, launch Neovim:

``` bash
nvim
```

Run:

``` vim
:Lazy sync
```

Wait for plugins to install, then restart:

``` vim
:qa
```

From the terminal:

``` bash
nvim
```

To open the plugin manager later:

``` vim
:Lazy
```

If `:Lazy` is reported as an unknown command, inspect startup errors:

``` vim
:messages
```

Check that Lazy.nvim exists:

``` bash
ls -la ~/.local/share/nvim/lazy/lazy.nvim
```

Check the Lazy bootstrap file:

``` bash
cat ~/.config/nvim/lua/config/lazy.lua
```

------------------------------------------------------------------------

## 13. Working with multiple files and splits

### Open multiple files

Use the file explorer (`Space + e`) or Telescope (`Space + f + f`) to
open files. Each opened file is represented as a buffer in Bufferline.

### Create a vertical split

``` vim
:vsplit
```

### Create a horizontal split

``` vim
:split
```

### Move between splits

Press `Ctrl + w`, then:

  Key   Action
  ----- ------------
  `h`   Move left
  `j`   Move down
  `k`   Move up
  `l`   Move right

### Close a split

``` text
Ctrl + w, then q
```

Or:

``` vim
:q
```

Close the current split without saving:

``` vim
:q!
```

Close all windows and exit Neovim:

``` vim
:qa
```

Close a split with `Ctrl+w`, then `q` without necessarily deleting its
buffer from Bufferline. The buffer can remain open and be selected
again.

------------------------------------------------------------------------

## 14. Full keyboard shortcut reference

The leader key is `Space`.

  Shortcut                Action
  ----------------------- -----------------------------------
  `Space + e`             Toggle Nvim-tree
  `Space + ff`            Find files
  `Space + fg`            Search text
  `Space + fb`            Find buffers
  `Space + fh`            Search help
  `Space + w`             Save file
  `Space + q`             Quit current window
  `Tab`                   Next buffer
  `Shift + Tab`           Previous buffer
  `Space + 1`             Select buffer 1
  `Space + 2`             Select buffer 2
  `Space + 3`             Select buffer 3
  `Space + 4`             Select buffer 4
  `Space + bd`            Close current buffer
  `Space + bo`            Close other buffers
  `Ctrl + Space`          Trigger completion in Insert Mode
  `Ctrl + n`              Next completion item
  `Ctrl + p`              Previous completion item
  `Ctrl + y`              Accept completion
  `Ctrl + e`              Hide completion menu
  `Ctrl + w`, `q`         Close current split
  `Ctrl + w`, `h/j/k/l`   Navigate splits

------------------------------------------------------------------------

## 15. Troubleshooting

### `nvim: command not found`

Install Neovim:

``` bash
sudo pacman -Syu neovim
```

Verify:

``` bash
nvim --version
```

### Zsh says `command not found: #`

Run:

``` bash
setopt interactivecomments
```

For a permanent fix:

``` bash
echo 'setopt interactivecomments' >> ~/.zshrc
```

### `:Lazy` or `:Lazy sync` is an unknown command

Check the startup messages:

``` vim
:messages
```

Check that the Lazy directory exists:

``` bash
ls -la ~/.local/share/nvim/lazy/lazy.nvim
```

Check `lua/config/lazy.lua` and ensure `require("config.lazy")` is
present in `init.lua`.

### `module 'telescope.builtin' not found`

This can happen if Telescope is required before Lazy.nvim has
initialized plugins.

Make sure this line appears before plugin-dependent keybindings in
`init.lua`:

``` lua
require("config.lazy")
```

Use function-based mappings:

``` lua
vim.keymap.set("n", "<leader>ff", function()
  require("telescope.builtin").find_files()
end)
```

### Blink completion does not appear

-   Press `i` to enter Insert Mode.
-   Type a word that already appears in the current buffer.
-   Press `Ctrl + Space`.
-   Check that Blink is installed in `:Lazy`.
-   Check errors with `:messages`.

Without an LSP server, completion is limited to configured sources such
as buffer words, paths, and snippets.

### Split closes but file remains in Bufferline

This is expected. A split is a window; a buffer is an open file. Closing
a window does not always delete the buffer.

Use `Space + bd` to delete the current buffer.

### Check plugin status

Open:

``` vim
:Lazy
```

Check that the plugins are installed and loaded as expected.

------------------------------------------------------------------------

## 16. Verification checklist

Use this checklist after installation:

-   [ ] `nvim --version` works.
-   [ ] `:Lazy` opens.
-   [ ] Evangelion colorscheme is active.
-   [ ] Lualine appears at the bottom.
-   [ ] `Space + e` opens Nvim-tree.
-   [ ] `Space + ff` opens Telescope.
-   [ ] `Space + fg` opens live grep.
-   [ ] `Ctrl + Space` opens Blink completion in Insert Mode.
-   [ ] Bufferline displays multiple open buffers.
-   [ ] `Tab` and `Shift + Tab` switch buffers.
-   [ ] `:vsplit` and `:split` create split windows.
-   [ ] `Ctrl + w`, `q` closes the current split.
-   [ ] Starting `nvim` without a filename opens the NERV dashboard.
-   [ ] Dashboard buttons launch their corresponding actions.

------------------------------------------------------------------------

## 17. Future enhancements

The current setup provides a useful editor foundation. The following are
optional next steps, not yet included in this configuration:

1.  **Mason.nvim + LSP:** Install language servers for diagnostics,
    go-to-definition, hover documentation, and language-aware
    completion.
2.  **Treesitter:** Improve syntax parsing and highlighting.
3.  **Which-key:** Display available keybindings after pressing the
    leader key.
4.  **Gitsigns:** Show Git changes in the sign column.
5.  **Formatting and linting:** Configure formatters and linters for the
    languages used.

Install and configure these individually after the core setup is stable.

------------------------------------------------------------------------

## 18. Useful references

-   [Neovim documentation](https://neovim.io/doc/)
-   [Lazy.nvim](https://github.com/folke/lazy.nvim)
-   [Evangelion.nvim](https://github.com/xero/evangelion.nvim)
-   [Lualine.nvim](https://github.com/nvim-lualine/lualine.nvim)
-   [Telescope.nvim](https://github.com/nvim-telescope/telescope.nvim)
-   [Nvim-tree](https://github.com/nvim-tree/nvim-tree.lua)
-   [Blink.cmp](https://github.com/Saghen/blink.cmp)
-   [Bufferline.nvim](https://github.com/akinsho/bufferline.nvim)
-   [Alpha-nvim](https://github.com/goolord/alpha-nvim)

------------------------------------------------------------------------

**End of guide.**

The configuration is intended for the user's Arch Linux environment and
uses a Space leader key with an Evangelion / EVA-01 visual theme.
