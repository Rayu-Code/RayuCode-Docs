# 3. Providers & authentication

Public **RayuCode** releases (CLI/TUI, Desktop, and VS Code) connect directly to
Rayu's unified model gateway (`https://gateway.rayucode.com`), giving you access
to every model in your plan catalog through one sign-in — with automatic token
refresh, prompt-cache accounting, and live model discovery.

---

## Two ways to authenticate

| Method | Best for | Where credentials live |
|---|---|---|
| **Rayu account (OAuth)** | Interactive CLI/TUI, Desktop app, VS Code extension | CLI: `~/.rayu/rayu-auth.json`<br/>Desktop: `~/.rayu/auth/desktop.json`<br/>VS Code: `~/.rayu/auth/vscode.json` |
| **Rayu API key (`RAYU_API_KEY`)** | Headless CI, scripts, containers, external tools, `/claude-code`, and [API callers](./15-api-keys.md) | Environment variable `RAYU_API_KEY`, or `~/.config/rayucode/rayu.env` |

Both paths authenticate against Rayu's gateway and respect your plan's model
catalog and credit limits.

---

## Signing in with your Rayu account

### CLI & Terminal UI

From your shell:

```bash
rayu login               # opens browser login on https://rayucode.com
rayu login --no-browser  # prints a QR code / URL for headless or SSH terminals
rayu account login       # explicit Rayu account subcommand
rayu account status      # print email, plan tier, and credit summary
```

Inside an interactive TUI session, run `/login` or `/connect`. If your browser
session expires, Rayu automatically refreshes tokens on the next request; if
refresh fails, `/login` opens cleanly without requiring `/logout` first.

### Desktop & VS Code

In protocol `v1.21+` (`shared_daemon_v1`), the Desktop app and VS Code extension
share the same background `rayu serve` / `rayu api-bridge` daemon as the CLI
while keeping separate per-product Rayu sign-in files:

- **RayuCode Desktop:** `~/.rayu/auth/desktop.json` (signs in via the Account screen or welcome screen using `https://rayucode.com/cli-login?...&client=desktop` and `https://api.rayucode.com/api/desktop/token`).
- **RayuCode for VS Code:** `~/.rayu/auth/vscode.json` (signs in via VS Code's built-in `rayu` Authentication Provider).

This means signing out in Desktop or VS Code does not unexpectedly log out your
CLI session, while both surfaces share `~/.rayu/sessions/`, `~/.rayu/mcp.json`,
`~/.rayu/skills/`, and `~/.rayu/config.toml`.

---

## Using a Rayu API key (`RAYU_API_KEY`)

When running in CI, Docker, or a non-interactive environment — or when you want
to call Rayu-hosted models from your own code — export a `rayu_sk_live_…` key:

```bash
export RAYU_API_KEY="rayu_sk_live_your_key_here"
rayu run "summarize the git diff"
```

Or save it securely in `~/.config/rayucode/rayu.env` (mode `0600`) so the daemon
loads it automatically:

```ini
RAYU_API_KEY=rayu_sk_live_your_key_here
```

Keys are created in **Dashboard → API Keys** (`https://rayucode.com/dashboard/api-keys`).
Note that API keys require a **Pro, Plus, Max**, or eligible team plan; see
[API keys and the Rayu API](./15-api-keys.md) for key allowlists, caps, and SDK
examples.

---

## Live model discovery & catalog refresh

Rayu does not rely on a frozen release allowlist for hosted models. Whenever the
gateway adds or updates a model enabled for your plan:

- The daemon fetches your live catalog from the gateway (`GET /v1/models`) and
  caches it per endpoint.
- New models appear automatically in `/model`, `rayu model list`, Desktop's model
  picker, and the VS Code extension without waiting for a binary upgrade.
- If a refresh fails due to offline status, network error, or upstream hiccup,
  Rayu preserves your **last good catalog** rather than dropping models.

Force a fresh catalog fetch at any time:

```text
/refresh-model-list
```

Or check configured authentication status and diagnostics from the CLI:

```bash
rayu auth status
rayu auth doctor --validate
rayu provider current
rayu model list --verbose
```

---

## Signing out

```bash
rayu logout             # clear CLI OAuth session, saved RAYU_API_KEY, and cached catalogs
rayu logout rayu-api    # clear only the saved RAYU_API_KEY while keeping OAuth
rayu account logout     # equivalent account logout
```

In the TUI, run `/logout`.

## Next

Next: [Models →](./04-models.md)
