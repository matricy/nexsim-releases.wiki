# Editor Setup

Install `nex-lsp` first (see [[Installing nex-lsp|Installing-nex-lsp]]).

## VS Code

1. Download the `.vsix` package from [Latest Release](https://github.com/matricy/nexsim-releases/releases/latest).
2. Install it:
   ```bash
   code --install-extension nexsim-vhdl-*.vsix
   ```
3. If `nex-lsp` is not on your `PATH`, set `"nexsim.lsp.path"` in VS Code settings to the full binary path.

## Neovim

### Neovim 0.11+ (built-in `vim.lsp.config`)

Add to your `init.lua`:

```lua
vim.lsp.config("nex_lsp", {
  cmd = { "nex-lsp" },
  filetypes = { "vhdl" },
  root_markers = { "nex.toml", ".git" },
})
vim.lsp.enable("nex_lsp")
```

> **Linux file watching:** Neovim disables recursive LSP file watching by default on Linux. To enable live reload on external `.vhd`/`nex.toml` edits, add `capabilities = { workspace = { didChangeWatchedFiles = { dynamicRegistration = true } } }` to the config above.

### Neovim 0.10

```lua
vim.api.nvim_create_autocmd("FileType", {
  pattern = "vhdl",
  callback = function(args)
    vim.lsp.start({
      name = "nex_lsp",
      cmd = { "nex-lsp" },
      root_dir = vim.fs.root(args.buf, { "nex.toml", ".git" }) or vim.fn.getcwd(),
    })
  end,
})
```

## Other LSP Editors (Helix, Zed, Emacs)

`nex-lsp` communicates over **stdio** with no CLI flags required:

- **Command:** `nex-lsp`
- **File extensions:** `.vhd`, `.vhdl`
- **Root markers:** `nex.toml`, `.git`

**Helix (`~/.config/helix/languages.toml`):**

```toml
[language-server.nex-lsp]
command = "nex-lsp"

[[language]]
name = "vhdl"
language-servers = ["nex-lsp"]
roots = ["nex.toml", ".git"]
```
