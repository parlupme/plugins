# Parlup Plugins & One-Click Connect

Official Remote MCP (`https://parlup.me/mcp`) plugin bundle and quick-connect guide for **Cursor**, **VS Code**, **Claude Code**, **Codex**, **Gemini CLI**, and **Antigravity**.

## One-Click Install (IDEs)

- **Cursor:** [Add Parlup to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=parlup&config=eyJ1cmwiOiJodHRwczovL3Bhcmx1cC5tZS9tY3AifQ==)
- **VS Code / GitHub Copilot:** [Add Parlup to VS Code](vscode:mcp/install?%7B%22name%22%3A%22parlup%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fparlup.me%2Fmcp%22%7D)

## One-Line CLI Setup

- **Claude Code:**
  ```sh
  claude mcp add --transport http parlup https://parlup.me/mcp
  ```
- **Codex:**
  ```sh
  codex mcp add parlup --url https://parlup.me/mcp && codex mcp login parlup
  ```
- **Gemini CLI:**
  ```sh
  gemini mcp add -s user -t http parlup https://parlup.me/mcp
  ```

## Install Official Plugin Bundle

### Claude Code
```sh
/plugin marketplace add parlupme/plugins
/plugin install parlup@parlup
```

### Codex
Add to `~/.codex/config.toml` or install from `https://github.com/parlupme/plugins.git`:
```toml
[marketplaces.parlup]
source_type = "git"
source = "https://github.com/parlupme/plugins.git"
ref = "main"

[plugins."parlup@parlup"]
enabled = true
```

### Antigravity
Copy `plugins/parlup/` into `~/.gemini/config/plugins/parlup/`.

## Authentication

Parlup Remote MCP supports **OAuth 2.0 (DCR + PKCE)** out of the box—your client will prompt you to authorize and claim or connect your `<handle>.parlup.me` address automatically.

For headless/CI usage, see [parlup.me/install.md](https://parlup.me/install.md).
