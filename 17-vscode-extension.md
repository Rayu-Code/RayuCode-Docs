# 17. VS Code extension

**RayuCode for VS Code** (`RayuCode.rayucode`) puts Rayu's coding agent directly
inside Visual Studio Code using the **same shared Rust daemon** (`rayu serve` +
`rayu api-bridge`, Harness API `v1.21+`) as the CLI and
[RayuCode Desktop](./08-desktop-app.md).

Sessions, skills (`~/.rayu/skills`), MCP servers (`~/.rayu/mcp.json`), and
config (`~/.rayu/config.toml`) stay synchronized automatically across VS Code,
Desktop, and the terminal.

- **Marketplace id:** [`RayuCode.rayucode`](https://marketplace.visualstudio.com/items?itemName=RayuCode.rayucode)
- **Requirement:** VS Code `^1.106.0` in a trusted local workspace (`untrustedWorkspaces` and `virtualWorkspaces` are disabled for tool safety)
- **Source repository:** [`Choeng-Rayu/rayucode-app`](https://github.com/Choeng-Rayu/rayucode-app)

---

## Automatic engine download & updates

You do **not** have to install the CLI separately before installing the
extension:

1. On startup, if no compatible `rayu` binary is found in `~/.rayu/builds/`,
   `~/.local/bin/`, or on `PATH` (or set via `rayucode.binaryPath`), VS Code
   **automatically downloads** the matching release binary from
   [`Choeng-Rayu/rayucode-v2`](https://github.com/Choeng-Rayu/rayucode-v2)
   GitHub Releases, verifies its `SHA256SUMS` checksum, and places it in the
   shared binary store (`~/.rayu/builds/versions/<ver>/` on Linux/macOS,
   `%LOCALAPPDATA%\rayu\builds\versions\<ver>\` on Windows).
2. When `rayucode.autoUpdateEngine` is enabled (the default), VS Code checks for
   engine updates on startup, after extension updates, and **every hour** in the
   background, applying verified upgrades cleanly when idle.

---

## Signing in cleanly alongside CLI and Desktop

VS Code attaches to the shared `rayu api-bridge` (`Hello.product = "vscode"`)
and signs in via VS Code's built-in `Rayu` Authentication Provider, storing
credentials separately in:

```text
~/.rayu/auth/vscode.json
```

Signing in or out inside VS Code never disturbs your CLI (`~/.rayu/rayu-auth.json`)
or Desktop (`~/.rayu/auth/desktop.json`) sign-in session.

---

## Workbench layout & panels

| Surface | Where it lives | What it does |
|---|---|---|
| **Workspace view** (`rayucode.chat` inside `rayucode` container) | **Secondary Sidebar** | Docked chat and session sidebar alongside your editor |
| **Mission Control panel** (`rayucode.workspace`) | **Editor tab** | Full-width RayuCode workspace (`Ctrl/Cmd+Shift+R`, or split beside via `Ctrl/Cmd+Alt+Shift+R`) synchronized over the same `SessionHub` |
| **Virtual Swarm tab** (`rayucode.swarm`) | **Editor tab** | Standalone 2D Virtual Agent Floor (`Open Virtual Swarm Tab`) showing worker telemetry, DMs, board messages, and shared plans |
| **Source Control & Changes** | **VS Code Source Control (`workbench.view.scm`)** | Inline diff previews in chat, while **Open Changes & Diff Review** (`rayucode.openChanges`) and **Review Changes in RayuCode** (`rayucode.scmOpenChanges`) focus VS Code's built-in SCM view |

> **Tip when dragging into webviews:** When dragging Explorer files into a VS
> Code webview panel, hold `Shift` while dropping, or use the Explorer right-click
> action **Add to RayuCode Context** (`rayucode.addToContext`).

---

## Keyboard shortcuts

| Command | Shortcut (macOS) | Shortcut (Windows / Linux) |
|---|---|---|
| `RayuCode: Open RayuCode` (`rayucode.openFromEditorTitle`) | `Cmd+Alt+R` | `Ctrl+Alt+R` |
| `RayuCode: Open RayuCode Beside Editor` (`rayucode.openBeside`) | `Cmd+Alt+Shift+R` | `Ctrl+Alt+Shift+R` |
| `RayuCode: Open Mission Control Panel` (`rayucode.openWorkspacePanel`) | `Cmd+Shift+R` | `Ctrl+Shift+R` |
| `RayuCode: Add Selection to RayuCode Context` (`rayucode.sendSelection`, editor focus) | `Cmd+Shift+L` | `Ctrl+Shift+L` |
| `RayuCode: Open Background Processes` (`rayucode.openBackgroundProcesses`) | `Alt+Shift+B` | `Alt+Shift+B` |

---

## Extension settings (11 settings)

Configure in VS Code **Settings** (`Cmd/Ctrl+,`) under **RayuCode**:

| Setting | Default | Description |
|---|---|---|
| `rayucode.openLocation` | `"secondarySidebar"` | Default launch location: `secondarySidebar`, `beside`, or `editorTab` |
| `rayucode.showEditorTitleIcon` | `true` | Show the RayuCode Fox icon button in the Editor Tab Bar |
| `rayucode.contextActionsAutoSubmit` | `false` | Auto-submit prompts from contextual code/terminal actions (`false` prefill for review) |
| `rayucode.apiSocketPath` *(machine)* | `""` | Custom path to `rayu-api.sock` (`RAYU_API_SOCKET` / runtime default when empty) |
| `rayucode.binaryPath` *(machine)* | `""` | Custom path to the `rayu` binary (`""` uses discovered/managed binaries) |
| `rayucode.autoStartBridge` *(machine)* | `true` | Automatically start `rayu --no-update api-bridge` if no bridge is listening |
| `rayucode.autoUpdateEngine` *(machine)* | `true` | Automatically check GitHub Releases for newer `rayu` engine binaries every hour |
| `rayucode.theme` | `"auto"` | Theme polarity: `auto`, `dark` (Warm Graphite Dark), `light` (Warm Paper Light), or `vscode` (inherit VS Code tokens) |
| `rayucode.accent` | `"green"` | Brand accent color: `green` (Rayu Green) or `blue` (Ocean Blue) |
| `rayucode.defaultPermissionMode` | `"default"` | Default permission mode for new sessions: `default`, `acceptEdits`, `plan`, `fullManage`, or `orchestrator` |
| `rayucode.runtime.socketPath` *(machine)* | `""` | Legacy alias for `rayucode.apiSocketPath` |

---

## Contributed commands (35 commands)

All commands are available in the VS Code Command Palette (`Cmd/Ctrl+Shift+P`)
under the **RayuCode** category:

- **Workbench & Sessions:** `Open RayuCode`, `Open RayuCode Beside Editor`,
  `New Session`, `Resume Session`, `Focus RayuCode Sidebar`,
  `Open Mission Control Panel`, `Open Swarm Mission Control`,
  `Open Virtual Swarm Tab`, `Open Agents & Personas`, `Open Automations`,
  `Open Plugins, MCP & Skills`, `Open Background Processes`,
  `Open Remote Access`, `Open RayuCode Settings`
- **Browser, Terminal & Source Control:** `Open Terminal in VS Code`,
  `Open Browser in VS Code`, `Open Changes & Diff Review`,
  `Review Changes in RayuCode`, `Review Working Tree Diff with RayuCode`,
  `Draft Commit Message with RayuCode`
- **Editor, Explorer, Diagnostics & Terminal Actions:**
  `Add Selection to RayuCode Context`, `Add to RayuCode Context`,
  `Ask RayuCode about this...`, `Explain Selection with RayuCode`,
  `Refactor / Fix Selection with RayuCode`, `Generate Tests with RayuCode`,
  `Fix with RayuCode`, `Explain Error with RayuCode`,
  `Ask RayuCode about Terminal Output`, `Fix Terminal Error with RayuCode`
- **Engine, Quick Actions & Account:** `Reload Daemon / Restart API Bridge`,
  `Install or Update Rayu Engine`, `RayuCode Quick Actions`,
  `Sign In to RayuCode`, `Sign Out of RayuCode`

> **Note on shared daemons:** When VS Code attaches to an existing shared daemon
> started by the CLI or Desktop app, Runtime status displays `Shared` ownership
> rather than a private child PID. Use **RayuCode: Reload Daemon / Restart API Bridge**
> to restart the bridge cleanly.

## Next

Next: [Telegram bot →](./16-telegram.md)
