# RayuCode Documentation

Public documentation for **RayuCode** — the **Rayu CLI & TUI (`rayu`)**,
**[RayuCode Desktop](./08-desktop-app.md)**, **[RayuCode for VS Code](./17-vscode-extension.md)**,
and the hosted **[Rayu API](./15-api-keys.md)** (`https://gateway.rayucode.com`).

Public releases connect directly to your Rayu account (`rayu login`) or
`RAYU_API_KEY` and share one background `rayu` daemon across CLI, Desktop, and
VS Code.

---

## Install

**CLI & Terminal UI:**

```bash
curl -fsSL https://rayucode.com/install | bash     # macOS / Linux
```

```powershell
irm https://rayucode.com/install.ps1 | iex         # Windows PowerShell
```

**RayuCode Desktop:**

```bash
curl -fsSL https://rayucode.com/desktop | bash     # macOS / Linux
```

```powershell
irm https://rayucode.com/install-desktop.ps1 | iex   # Windows PowerShell
```

See [Installation](./01-installation.md) or <https://rayucode.com/download> for
Windows Store / SmartScreen notes, `preview`/`stable` release channels, legacy
Node v2 migration, and building from
[`Choeng-Rayu/rayucode-v2`](https://github.com/Choeng-Rayu/rayucode-v2) or
[`Choeng-Rayu/rayucode-app`](https://github.com/Choeng-Rayu/rayucode-app).

---

## First session

```bash
cd my-project
rayu             # signs in with your Rayu account on first launch
```

See [Quickstart](./02-quickstart.md) for the full walkthrough.

---

## One-shot and scripting

```bash
rayu run "summarize the last 5 commits"
rayu run --json "list all public structs in src/"
```

See [Headless & CI](./30-headless-and-ci.md).

---

## Documentation

### Get started

- [Installation](./01-installation.md)
- [Quickstart](./02-quickstart.md)
- [Desktop app](./08-desktop-app.md)
- [VS Code extension](./17-vscode-extension.md)
- [Telegram bot](./16-telegram.md)

### Guides

- [Keyboard & input](./22-keyboard-and-input.md)
- [Permissions & safety](./23-permissions-and-plan-mode.md)
- [Sessions & checkpoints](./24-sessions-and-checkpoints.md)
- [Memory & project instructions](./25-memory-and-project-instructions.md)
- [Skills & plugins](./26-skills-and-plugins.md)
- [MCP servers](./27-mcp.md)
- [Subagents & the orchestrator](./28-subagents-and-orchestrator.md)
- [Hooks](./29-hooks.md)
- [Headless & CI](./30-headless-and-ci.md)
- [IDEs & terminals](./31-ide-and-terminals.md)
- [Remote SSH, ACP & bridges](./11-remote-ssh-and-bridges.md)
- [Media generation](./32-media-generation.md)

### Models and providers

- [Models](./04-models.md)
- [Providers & authentication](./03-providers.md)
- [API keys and the Rayu API](./15-api-keys.md)
- [Audio API (STT, TTS & Live Translation)](./33-audio-api.md)

### Plans and billing

- [Subscription plans](./18-subscription-plans.md)
- [Credits and limits](./19-credits-and-limits.md)
- [How tokens are charged](./20-how-token-credit-charge.md)
- [Payment, Refunds, and Subscription Policies](./21-policies.md)

### Reference

- [CLI reference](./06-cli-reference.md)
- [Slash commands](./07-slash-commands.md)
- [Configuration](./05-configuration.md)
- [Telemetry & privacy](./09-telemetry-and-privacy.md)
- [Troubleshooting](./10-troubleshooting.md)
- [Changelog](./CHANGELOG.md)
