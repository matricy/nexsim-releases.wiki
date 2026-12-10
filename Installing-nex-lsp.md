# Installing `nex-lsp`

`nex-lsp` is the standalone VHDL Language Server for Nexsim (diagnostics, hover, go-to-definition, references, rename, completion, document symbols, semantic tokens, folding, and multi-file workspaces).

## 1. Download Binary

Download the binary for your platform from [Latest Release](https://github.com/matricy/nexsim-releases/releases/latest):

| Platform | Asset |
| --- | --- |
| macOS (Apple Silicon) | `nex-lsp-darwin-arm64` |
| macOS (Intel) | `nex-lsp-darwin-x64` |
| Linux (x86_64) | `nex-lsp-linux-x64` |
| Windows (x86_64) | `nex-lsp-windows-x64.exe` |

## 2. Install on `PATH`

### macOS / Linux

```bash
chmod +x nex-lsp-<platform>
mv nex-lsp-<platform> /usr/local/bin/nex-lsp
```

On macOS, if Gatekeeper blocks the downloaded binary:

```bash
xattr -d com.apple.quarantine /usr/local/bin/nex-lsp
```

### Windows

Rename `nex-lsp-windows-x64.exe` to `nex-lsp.exe` and move it into a directory on your `PATH` (for example, `%USERPROFILE%\.local\bin`).

## 3. Workspace Configuration (`nex.toml`)

**Zero-config by default:** opening any folder recursively discovers all `.vhd` and `.vhdl` files into the `work` library.

For custom libraries or exclusions, add a `nex.toml` at your project root:

```toml
exclude = ["sim/**", "vendor/**"]

[libraries.mylib]
files = ["lib/**/*.vhd"]

[libraries.work]
files = ["src/**/*.vhd"]
```

Next: [[Editor Setup|Editor-Setup]] · [Supported VHDL Features](https://nexsim.dev/docs/reference/supported-features/)
