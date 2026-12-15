# 2. Quickstart

You have `rayu` installed. This page takes you from zero to your first solved
task in about two minutes — whether you start in the **terminal (CLI/TUI)**,
**[RayuCode Desktop](./08-desktop-app.md)**, or the **[VS Code extension](./17-vscode-extension.md)**.

---

## 1. Sign in

Start `rayu` inside any project folder:

```bash
cd ~/projects/my-app
rayu
```

On first launch, Rayu walks you through signing in with your Rayu account
(OAuth in your browser) or pasting a `RAYU_API_KEY` (`rayu_sk_live_…`).

You can also sign in directly from the shell:

```bash
rayu login               # opens browser sign-in
rayu login --no-browser  # prints QR code / URL for SSH or headless boxes
rayu account status      # check your signed-in account, plan, and credits
```

If you prefer an API key (`Pro`, `Plus`, `Max`, or team plans with API access):

```bash
export RAYU_API_KEY="rayu_sk_live_your_key_here"
```

---

## 2. Ask your first question

Type directly into the prompt bar at the bottom of the screen and press `Enter`:

```text
Explain how authentication works in this repo. Give me file paths.
```

Rayu explores the workspace using its built-in tools (`read`, `glob`, `grep`,
`agentgrep`, `bash`), streams its thinking and answer, and tracks file diffs and
token/credit totals cleanly.

---

## 3. Useful everyday workflows

Reference specific files or symbols with `@` (autocomplete triggers as you type):

```text
@src/auth/session.rs check if expired refresh tokens can race
```

Run a quick shell check inline without starting an agent turn using `!`:

```text
!git status --short
```

Ask a quick side question without interrupting or cluttering your main thread:

```text
/btw what does the retry helper return on 429?
```

Let Rayu plan before making changes — press `Shift+Tab` in the TUI to cycle
permission modes (`Full Manage → Plan → Ask → Auto-edit → Orchestrator`), or use
`/plan`:

```text
/plan split the config parser into validation and loading modules
```

---

## 4. Keys you will actually use

| Key (TUI) | Action |
|---|---|
| `Enter` | Send prompt |
| `Shift+Enter` or `Alt+Enter` | Insert newline (run `/terminal-setup` if `Shift+Enter` sends instead of breaking a line) |
| `Shift+Tab` | Cycle permission mode (`Full Manage / Plan / Ask / Auto-edit / Orchestrator`) |
| `Ctrl+Tab` / `Ctrl+T` | Toggle queue vs steer mode while a turn is running |
| `Alt+N` | Open the Project Activity Dashboard (`/activity`) for background tasks & swarm workers |
| `Alt+R` | Review pending file changes (`/changes`) |
| `Esc` | Cancel an active turn, or rewind conversation history on an empty prompt |
| `Ctrl+C` (twice) / `Ctrl+D` | Quit the TUI (live background sessions stay in the daemon) |

See [Keyboard & input](./22-keyboard-and-input.md) for the full TUI keymap,
[RayuCode Desktop](./08-desktop-app.md) for Desktop shortcuts, and
[VS Code extension](./17-vscode-extension.md) for IDE shortcuts.

---

## 5. Run one-shot tasks from scripts

Skip the interactive UI whenever you want a single command or JSON output:

```bash
rayu run "summarize the last 5 commits"
rayu run --json "list all TODO comments in src/"
```

See [Headless & CI](./30-headless-and-ci.md) for `rayu run --ndjson`, CI scripts,
and GitHub Actions workflows.

---

## 6. Use Desktop or VS Code with the same engine

All three official products connect to the **same shared `rayu` daemon** on your
machine while storing independent Rayu sign-in sessions per product:

- **CLI/TUI:** `~/.rayu/rayu-auth.json`
- **Desktop App:** `~/.rayu/auth/desktop.json` ([Desktop guide](./08-desktop-app.md))
- **VS Code Extension (`RayuCode.rayucode`):** `~/.rayu/auth/vscode.json` ([VS Code guide](./17-vscode-extension.md))

Your saved sessions (`~/.rayu/sessions/`), MCP servers (`~/.rayu/mcp.json`),
skills (`~/.rayu/skills/`), and settings (`~/.rayu/config.toml`) are shared
across all three surfaces automatically.

## Next

Next: [Providers →](./03-providers.md)
