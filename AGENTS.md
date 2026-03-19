# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This repo is a **declarative plugin collection** (22 LSP plugins for Claude Code) — it has no build system, no package manager, no test framework, and no runnable application. Development consists of editing JSON config files and Bash shell scripts.

### Linting

- **JSON validation:** `find . -name "*.json" \( -path "*/.claude-plugin/*" -o -name ".lsp.json" -o -name "hooks.json" \) -exec jq empty {} +`
- **Shell linting:** `shellcheck */hooks/check-*.sh` (requires `shellcheck`; install via `apt-get install -y shellcheck`)

### Testing hook scripts

Each plugin has a `hooks/check-<name>.sh` script that auto-detects/installs its LSP binary. To test one:

```bash
bash <plugin>/hooks/check-<name>.sh
```

These scripts are idempotent — they exit silently if the LSP binary is already installed.

### LSP server smoke test

To verify an LSP server responds to the protocol, pipe an `initialize` JSON-RPC message via stdio. Example with pyright:

```bash
export PATH="$PATH:$HOME/go/bin:$HOME/.local/bin"
INIT='{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"processId":null,"rootUri":"file:///tmp/test","capabilities":{}}}'
printf "Content-Length: %d\r\n\r\n%s" "${#INIT}" "$INIT" | timeout 5 pyright-langserver --stdio 2>/dev/null | head -c 2000
```

### Gotchas

- `pip install pyright` installs binaries to `~/.local/bin` which may not be on `PATH`. Export `PATH="$PATH:$HOME/.local/bin"` before using `pyright-langserver`.
- `go install` installs binaries to `~/go/bin`. Export `PATH="$PATH:$HOME/go/bin"` before using `gopls`.
- Some hook scripts (e.g. `clangd`, `jdtls`, `lua-language-server`) fall back to Homebrew which is not available on Linux cloud VMs. These plugins require manual installation on Linux.
