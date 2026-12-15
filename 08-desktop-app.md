# 8. RayuCode Desktop

**RayuCode Desktop** is the native desktop app for macOS, Windows, and Linux. It
runs on the same shared Rust `rayu` engine (`rayu api-bridge` over protocol
`v1.21+`) as the CLI/TUI and [VS Code extension](./17-vscode-extension.md), so
your sessions, skills, MCP servers, and settings stay synced across every window.

- **Download:** <https://rayucode.com/download> (macOS/Linux script: `https://rayucode.com/desktop`, Windows script: `https://rayucode.com/install-desktop.ps1`)
- **Source & releases:** [`Choeng-Rayu/rayucode-app`](https://github.com/Choeng-Rayu/rayucode-app)

---

## Install & platform signing notes

### macOS & Linux

```bash
curl -fsSL https://rayucode.com/desktop | bash
```

- **Linux:** `.AppImage`, `.deb`, `.rpm`, and `.tar.gz` installers are published
  with verified `SHA256SUMS` and run with no OS security popup.
- **macOS:** Installing via the terminal script fetches the verified archive cleanly
  without triggering browser Gatekeeper quarantine on unsigned `.dmg` downloads.

### Windows

- **Microsoft Store:** Recommended on Windows 11 PCs with Smart App Control
  enabled — Store-distributed `.appx` packages are signed by Microsoft with no
  SmartScreen warning.
- **Direct installer / PowerShell:** Run:

```powershell
irm https://rayucode.com/install-desktop.ps1 | iex
```

Direct `.exe` / portable `.zip` assets from GitHub Releases follow `SHA256SUMS`
verification (check release notes for SignPath Authenticode status vs unsigned
preview builds).

Desktop bundles the matching `rayu` engine binary inside the app and shares
updates via `~/.rayu/builds/versions/<ver>/` (`%LOCALAPPDATA%\rayu\builds\versions\<ver>\`
on Windows).

---

## Signing in cleanly alongside CLI & VS Code

RayuCode Desktop connects to the shared local `rayu api-bridge` socket
(`$XDG_RUNTIME_DIR/rayu-api.sock` / `\\.\pipe\rayu-api`) while storing its own
OAuth credentials independently:

```text
~/.rayu/auth/desktop.json
```

Sign in from the welcome screen or **Settings → Account & Usage** (browser
OAuth opens `https://rayucode.com/cli-login?...&client=desktop` and exchanges
the loopback token via `https://api.rayucode.com/api/desktop/token`), or use
`RAYU_API_KEY` in `~/.config/rayucode/rayu.env`. Signing out of Desktop never logs out your CLI
(`~/.rayu/rayu-auth.json`) or VS Code (`~/.rayu/auth/vscode.json`) session.

---

## Workspaces & navigation

Switch between core views from the left navigation rail:

| View | Purpose |
|---|---|
| **Home** | Create new sessions, switch projects/worktrees, browse conversation threads |
| **Swarm** | Monitor live Orchestrator worker lanes, task progress, and shared plan proposals |
| **Automations** | Manage scheduled agent runs and permission defaults |
| **Plugins** | Browse and configure Skills and MCP servers |
| **Changes** | Inspect workspace git status, stage/unstage diffs, and switch branches |
| **Telegram Remote** | Pair your mobile Telegram bot and check live machine link status |
| **Settings (`Cmd/Ctrl+,`)** | Six sections: **Account & Usage**, **Appearance**, **Voice**, **Models & Inference**, **Connections & Daemon**, and **Keyboard Shortcuts** |

Press **`Cmd/Ctrl+;`** from anywhere to toggle the quick **Side Chat Drawer**.

---

## Composer & the five permission modes

The Composer shares the full engine surface with the terminal:

- **Slash commands (`/`):** Type `/` for the command menu, including `/claude-code`,
  `/claude-desktop`, `/plan`, `/compact`, and installed skills.
- **Context & media:** Attach files via drag-and-drop or `@` mentions, paste
  images, or use microphone dictation (**Voice**).
- **Queue vs Steer while busy:** Press `Enter` using the selected busy behavior
  (**Steer** sends immediately without killing the turn; **Queue** waits until
  the turn completes), or press **`Alt+Enter`** (`Option+Enter` on macOS) to use
  the opposite mode for that message.
- **Five permission modes:** Select from the Composer mode selector or press
  **`Shift+Tab`**:
  - **Ask** (`default`) — prompts before tools that modify files or run commands
  - **Auto-edit** (`acceptEdits`) — applies edits directly; confirms commands
  - **Plan** (`plan`) — investigates and writes a plan without changing files
  - **Full Manage** (`fullManage`) — executes tools cleanly with the destructive-command gate
  - **Orchestrator** (`orchestrator`) — coordinates delegated workers in parallel

---

## Right Inspector & document previews

Sessions open an adaptive Right Inspector panel beside the chat:

- **Core tabs:** **Environment & Context**, **Terminal** (`Cmd/Ctrl+J`),
  **Changes & Diff**, **Preview** (live localhost browser), and **Files**.
- **Built-in studios & viewers:** Opens live inspectors for code files, Markdown,
  Mermaid diagrams, PowerPoint slides, Excel spreadsheets, Word documents, PDFs,
  JSON/YAML data trees, Jupyter notebooks, images, audio, and video.
- Dragging the divider leftward narrows the chat area until it snaps cleanly;
  press **`Cmd/Ctrl+1`** anytime to restore a collapsed chat pane.

---

## Desktop keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Enter` | Send message (or steer/queue according to current composer mode) |
| `Shift+Enter` | Insert newline |
| `Alt+Enter` (`Option+Enter`) | Queue when in Steer mode, or steer when in Queue mode |
| `Shift+Tab` | Cycle permission modes (`Ask`, `Auto-edit`, `Plan`, `Full Manage`, `Orchestrator`) |
| `Cmd/Ctrl+Shift+S` | Toggle left sidebar |
| `Cmd/Ctrl+[` / `Cmd/Ctrl+]` | Navigate back / forward |
| `Cmd/Ctrl+J` | Toggle Terminal tab in Right Inspector |
| `Cmd/Ctrl+1` | Restore clipped chat pane |
| `Cmd/Ctrl+;` | Toggle Side Chat Drawer |
| `Cmd/Ctrl+,` | Open or close Settings |

## Next

Next: [VS Code extension →](./17-vscode-extension.md)
