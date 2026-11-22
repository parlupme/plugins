# Parlup Plugins

Official Remote MCP (`https://parlup.me/mcp`) plugin bundle for **Antigravity**, **Claude Code**, and **Codex**.

## Install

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
