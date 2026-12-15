# 17. VS Code extension

**RayuCode for VS Code** (`RayuCode.rayucode`) puts Rayu's coding agent directly
inside VS Code using the **same Rust daemon engine** (`rayu api-bridge`) as the CLI
and [RayuCode Desktop](./08-desktop-app.md).

Sessions, skills (`~/.rayu/skills`), MCP servers (`~/.rayu/mcp.json`), and
config (`~/.rayu/config.toml`) stay synchronized automatically across VS Code,
Desktop, and the terminal.

- **Marketplace id:** [`RayuCode.rayucode`](https://marketplace.visualstudio.com/items?itemName=RayuCode.rayucode)
- **Requirement:** VS Code `^1.106.0` in a trusted local workspace (virtual and untrusted workspaces are disabled for tool safety)
- **Source repository:** [`Choeng-Rayu/rayucode-app`](https://github.com/Choeng-Rayu/rayucode-app)

---

## Automatic engine download & updates

You do **not** have to install the CLI separately before installing the
extension:

1. If no `rayu` binary is found in `~/.rayu/builds/`, `~/.local/bin/`, or on `PATH`
   (or set via `rayucode.binaryPath`), VS Code **automatically downloads** the
   matching target binary from [`Choeng-Rayu/rayucode-v2`](https://github.com/Choeng-Rayu/rayucode-v2)
   GitHub Releases, verifies its `SHA256SUMS` checksum, and places it in the
   shared binary store (`~/.rayu/builds/versions/<ver>/` on Linux/macOS,
   `%LOCALAPPDATA%\rayu\builds\versions\<ver>\` on Windows).
2. When `rayucode.autoUpdateEngine` is enabled (the default), VS Code checks for
   engine updates shortly after startup and **every hour** in the background,
   upgrading smoothly between turns with `upgrade_runtime_v1` without breaking
   active conversations.

---

## Signing in cleanly alongside CLI and Desktop

VS Code attaches to the shared `rayu api-bridge` (`v1.21+`) and signs in via VS
Code's built-in `rayu` Authentication Provider, storing credentials separately in:

```text
~/.rayu/auth/vscode.json
```

Signing in or out inside VS Code never disturbs your CLI (`~/.rayu/rayu-auth.json`)
or Desktop (`~/.rayu/auth/desktop.json`) sign-in session.

---

## Layout & panels

| Surface | Where it lives | What it does |
|---|---|---|
| **Workspace panel** (`rayucode.workspace`) | **Secondary Sidebar** | Management hub for sessions, workspace context, background runs, integrations, and runtime status |
| **Chat tabs** (`rayucode.chat`) | **Editor area** | Each conversation opens in its own editor tab so multiple tasks can stream in parallel |
| **Swarm tab** (`rayucode.swarm`) | **Editor area** | Opens/activates automatically when Orchestrator/swarm work starts, showing workers, contracts, and activity |
| **Rayucode Context** | **Explorer sidebar** | Drop files directly into this Explorer pane to insert `@`-mentions without holding `Shift` |
| **Changes & Diffs** | **VS Code Source Control (`workbench.view.scm`)** | Clicking changed files delegates cleanly to VS Code's native SCM diff view alongside inline diff decorations (`rayucode.showInlineDiffs`) |

> **Tip when dragging into chat:** Webview panes in VS Code require holding
> `Shift` while dragging Explorer files into the chat editor; dropping into the
> Explorer **Rayucode Context** view works with a normal drag.

---

## Keyboard shortcuts

| Action | macOS | Linux / Windows |
|---|---|---|
| Open / focus Rayucode panel | `Cmd+Alt+R` | `Ctrl+Alt+R` |
| Open chat in editor tab | `Cmd+Alt+Shift+R` | `Ctrl+Alt+Shift+R` |
| Send current editor selection to Rayucode | `Cmd+Shift+R` | `Ctrl+Shift+R` |
| Add active file / selection to `@`-context | `Cmd+Shift+L` | `Ctrl+Shift+L` |
| Start new Rayucode session | `Alt+Shift+B` | `Alt+Shift+B` |

---

## Extension settings

Configure in VS Code **Settings** (`Cmd/Ctrl+,`) under **Rayucode**:

| Setting | Default | Purpose |
|---|---|---|
| `rayucode.binaryPath` | `""` | Custom path to the `rayu` binary (global user setting only; ignored from untrusted workspaces) |
| `rayucode.autoUpdateEngine` | `true` | Automatically download and apply verified `rayu` engine updates |
| `rayucode.defaultModel` | `""` | Override default model id for new editor sessions |
| `rayucode.defaultThinkingLevel` | `"medium"` | Default thinking effort (`off`, `low`, `medium`, `high`, `xhigh`) |
| `rayucode.permissionMode` | `"default"` | Default mode: `default` (Ask), `acceptEdits` (Auto-edit), `plan` (Plan), `fullManage` (Full Manage), or `orchestrator` |
| `rayucode.theme` | `"auto"` | Editor chat theme (`auto`, `rayu`, `rayu-dark`, `rayu-light`) |
| `rayucode.sendWith` | `"enter"` | Submit prompt with `enter` or `cmdEnter` |
| `rayucode.showInlineDiffs` | `true` | Show inline edit diff preview markers in open editors |
| `rayucode.mcpServers` | `{}` | Workspace-level MCP server overrides merged with `~/.rayu/mcp.json` |
| `rayucode.systemPrompt` | `""` | Extra instructions appended for sessions started from VS Code |
| `rayucode.runtime.socketPath` | `""` | Custom IPC socket / Windows named pipe path override for `api-bridge` |

---

## Commands (`Ctrl/Cmd+Shift+P`)

RayuCode registers **35 commands** in the VS Code Command Palette:

- **Sessions & Workspace:** `Open Panel`, `Open in Editor Tab`, `New Session`,
  `Search & Resume Session`, `Select Workspace Folder`, `Inspect Background Tasks`,
  `Open Swarm Workspace`, `View Tracked Changes`
- **Context & Selection:** `Add Selection to Context`, `Send Selection to Rayucode`,
  `Copy Focused Selection Target`, `Add Focused Context Item` (`addToContext`),
  `Remove Context Item`, `Open Context File`
- **Slash & Composer:** `Paste into Composer`, `Send Prompt`, `Cancel Turn`,
  `Manage Tool Permissions`, `Open Plan Mode`, `Rewind Checkpoints`
- **Models & Appearance:** `Switch Model`, `Set Reasoning Effort`,
  `Switch Theme`, `Open Settings`
- **Account & Integrations:** `Sign in to Rayu`, `Sign out`, `Refresh Account & Usage`,
  `Configure Telegram Bot`, `Configure GitHub Actions`
- **Runtime & Diagnostics:** `Runtime Doctor`, `Check for Engine Updates`,
  `Restart Engine`, `Open Engine Logs`, `Show Welcome Guide`,
  `Install / Configure Shell CLI`

> **Note on `Runtime Doctor`:** When VS Code attaches to a shared daemon already
> started by the CLI or Desktop app, Runtime Doctor intentionally shows `Shared`
> ownership instead of a private child PID. Run **Restart Engine** if you ever need
> to recycle the bridge locally.

## Next

Next: [Telegram bot →](./16-telegram.md)
