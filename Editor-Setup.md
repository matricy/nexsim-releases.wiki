# Editor Setup

VS Code, JetBrains, Zed, and Neovim **automatically download `nex-lsp`** on first `.vhd`/`.vhdl` open — no manual `PATH` setup required. (If `nex-lsp` is already on your `PATH`, editors use it automatically.)

## VS Code (and Cursor / Windsurf / VSCodium)

- **VS Code:** Install [**Nexsim VHDL**](https://marketplace.visualstudio.com/items?itemName=nexsim.nexsim-vhdl) from the VS Code Marketplace (or run `code --install-extension nexsim.nexsim-vhdl`).
- **Cursor / Windsurf / VSCodium:** Download `nexsim-vhdl-*.vsix` from [Latest Release](https://github.com/matricy/nexsim-releases/releases/latest) and install via Extensions -> `...` -> **Install from VSIX...** (Open VSX listing coming soon).
- Open any `.vhd` or `.vhdl` file — `nex-lsp` downloads automatically.

*Optional:* Override the binary with `"nexsim.lsp.path"` or update it anytime via **Nexsim: Download / Update Language Server**.

## JetBrains IDEs (2026.2+)

Works in IntelliJ IDEA, CLion, RustRover, PyCharm, WebStorm, Rider, and GoLand.

1. Download `nexsim-vhdl-*-jetbrains.zip` from [Latest Release](https://github.com/matricy/nexsim-releases/releases/latest) *(JetBrains Marketplace listing pending review)*.
2. Open **Settings → Plugins → ⚙️ → Install Plugin from Disk...**, select the `.zip`, and restart.
3. Open any `.vhd` or `.vhdl` file — `nex-lsp` downloads automatically.

*Optional:* Override the binary under **Settings → Tools → Nexsim VHDL** or update via **Tools → Download / Update Nexsim VHDL Language Server**.

## Zed

- Open **Extensions** (`Cmd+Shift+X` / `Ctrl+Shift+X`) and install **Nexsim VHDL** (or dev-install [`matricy/nexsim-zed`](https://github.com/matricy/nexsim-zed)).
- Open any `.vhd` or `.vhdl` file — `nex-lsp` downloads automatically.

*Tip:* If you have `vhdl_ls` installed, disable it in `settings.json` to avoid duplicate diagnostics:
```json
{ "languages": { "VHDL": { "language_servers": ["nex-lsp", "!vhdl_ls"] } } }
```

## Neovim (0.10 / 0.11+)

With `lazy.nvim` ([`matricy/nexsim.nvim`](https://github.com/matricy/nexsim.nvim), auto-downloads `nex-lsp`; run `:NexsimInstall` to update):

```lua
{
  "matricy/nexsim.nvim",
  ft = { "vhdl" },
  opts = {},
}
```

Or without a plugin on Neovim 0.11+ (requires `nex-lsp` on `PATH`):

```lua
vim.lsp.config("nex_lsp", {
  cmd = { "nex-lsp" },
  filetypes = { "vhdl" },
  root_markers = { "nex.toml", ".git" },
})
vim.lsp.enable("nex_lsp")
```

## Helix & Other stdio LSP Clients

Install `nex-lsp` on `PATH` first (see [[Installing nex-lsp|Installing-nex-lsp]]). `nex-lsp` speaks standard LSP over **stdio** with no CLI flags (extensions `.vhd`/`.vhdl`, roots `nex.toml` / `.git`).

**Helix (`~/.config/helix/languages.toml`):**

```toml
[language-server.nex-lsp]
command = "nex-lsp"

[[language]]
name = "vhdl"
language-servers = ["nex-lsp"]
roots = ["nex.toml", ".git"]
```
