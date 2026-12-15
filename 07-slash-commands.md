# 7. Slash commands

Type `/` at an empty prompt inside the CLI/TUI, **RayuCode Desktop**, or **VS Code**
to open the command menu. Built-in commands, loaded [skills](./26-skills-and-plugins.md),
and MCP prompt templates all appear in the same searchable palette.

> **SSH note:** Over `rayu --ssh`, commands run against the remote daemon. UI
> commands affect your local display, while local-only controls like
> `/telegram-bot` and nested `/ssh` are blocked cleanly. See
> [Remote SSH, ACP & bridges](./11-remote-ssh-and-bridges.md).

---

## Models, auth & accounts

| Command | Does |
|---|---|
| `/model`, `/models` | Open the interactive model picker; `/model <id>` switches immediately |
| `/refresh-model-list` | Bypass the catalog cache and fetch fresh models from the gateway |
| `/effort [low\|medium\|high\|max]` | Show or change reasoning effort |
| `/fast` | Toggle fast service tier when available |
| `/provider-test-coverage` (`/model-status`) | Show live verification evidence for the active model |
| `/login`, `/connect` | Sign in with your Rayu account (or import local credentials over SSH) |
| `/logout` | Clear local Rayu sign-in state |
| `/usage` | Show plan allowance, credits, and pacing window usage |
| `/productivity`, `/wrapped` | Generate a usage summary and dashboard visual |

---

## Modes, tasks & the swarm

> **Swarm commands in v3:** The old `/swarm` toggle was replaced by **Orchestrator**
> permission mode (press `Shift+Tab` in the TUI or pick **Orchestrator** in
> Desktop/VS Code) and the **Project Activity Dashboard** (`/activity`, `Alt+N`).

| Command | Does |
|---|---|
| `/plan` | Generate a structured implementation plan as a plan card |
| `/activity` (`Alt+N`) | Open the Project Activity Dashboard (all sessions, background tasks, swarm workers) |
| `/bg` | Jump straight to Background Tasks & Watchers |
| `/agents` | Configure model overrides per agent role |
| `/subagent` | Launch a manual in-process subagent (`/review`, `/judge`, etc.) |
| `/subagent-model` | Inspect or set default subagent model policy |
| `/swarm-prompt` | View or customize the routing instructions passed to Orchestrator workers |
| `/autoreview`, `/autojudge` | Toggle automatic end-of-turn review or judging |
| `/review`, `/judge` | Run a one-shot review or judge pass on current changes |
| `/todos`, `/todo` | Show the session's todo list card in chat |
| `/poke [on\|off\|status]` | Resume work on open todos or toggle automatic continuation |
| `/improve`, `/refactor`, `/test` | Launch autonomous improvement, refactoring, or verification loops |
| `/overnight` | Supervise a multi-step overnight coordinator run |

---

## Sessions, memory & context

| Command | Does |
|---|---|
| `/resume`, `/sessions`, `/session` | Open the session picker |
| `/active`, `/catchup`, `/back` | Inspect live running sessions or jump back to finished sessions |
| `/save [label]`, `/unsave` | Bookmark or unbookmark the active session |
| `/rename <name>` | Rename the current session |
| `/fork`, `/split` | Fork the conversation into a new parallel session |
| `/transfer` | Open a fresh session carrying compacted context and open todos |
| `/rewind [n\|undo]` | Rewind conversation messages (or `Esc` on an empty prompt) |
| `/compact [mode <m>]` | Compact conversation history (`reactive`, `proactive`, or `semantic`) |
| `/clear` | Clear conversation history and start fresh |
| `/cls`, `/clear-view` | Clear the visual viewport without dropping conversation context |
| `/context` | Inspect the full assembled prompt, active tools, and window usage |
| `/info` | Compact summary of session id, model, and token counters |
| `/transcript` | Open or print the current session's JSON transcript |
| `/memory [on\|off]` | Toggle auto-memory retrieval/extraction for this session |
| `/skills` | List loaded skills and endorsed recommendations |
| `/initiatives` | View tracked multi-session initiatives |

---

## Code review, files & git

| Command | Does |
|---|---|
| `/diff [off\|inline\|full\|file]` | Cycle or set diff display mode |
| `/changes` (`Alt+R`) | Open the interactive file-changes review overlay |
| `/keep [path\|all]` | Accept tracked file changes |
| `/undo [--force] [path\|all]` | Revert tracked file changes made by the agent |
| `/redo [path\|all]` | Re-apply undone file changes |
| `/git` | Print `git status --short --branch` for the workspace |
| `/commit`, `/commit-push`, `/merge` | Stage logical commits, push, or merge into your main branch |
| `/triage` | Triage GitHub issues and fix safe candidates |

---

## View, input & panels

| Command | Does |
|---|---|
| `/btw <question>` | Ask a quick side question in the side panel without touching main chat |
| `/observe` | Inspect live tool context in the side panel |
| `/splitview`, `/split-view` | Mirror chat in the side panel |
| `/theme`, `/colors` | Preview and customize TUI color themes |
| `/thinking-display [off\|full\|current]` | Control visibility of model thinking text |
| `/compact-notifications` | Toggle single-line swarm and file-activity banners |
| `/show-agentgrep-output` | Toggle inline full output for `agentgrep` searches |
| `/tool-call-details` | Show or hide extra technical arguments on tool rows |
| `/latex [on\|off\|status\|none\|unicode\|image]` | Configure inline LaTeX rendering |
| `/alignment` | Change centered vs left-aligned chat layout |
| `/voice` (`Ctrl+Space`), `/dictate` | Dictate a prompt via microphone or external command |
| `/cancel` | Cancel the current generation or pending remote flow |
| `/fix` | Recover a stalled session turn |

---

## Bridges, SSH, system & privacy

| Command | Does |
|---|---|
| `/claude-code [restore \| <model>]` | Configure or launch Anthropic's Claude Code CLI against Rayu (CLI/TUI, Desktop, VS Code) |
| `/claude-desktop [restore]` | Configure or restore Claude Desktop's Rayu profile bridge (CLI/TUI, Desktop, VS Code) |
| `/ssh` | Connect interactively to a remote machine over SSH |
| `/remote` | Manage LAN/Tailscale remote pairing and WebSocket gateway |
| `/telegram-bot`, `/disconnect-telegram` | Pair or unlink Telegram directly from TUI |
| `/config` | Open interactive `config.toml` settings |
| `/keys`, `/hotkeys` | Inspect personal key usage and check terminal keybinding conflicts |
| `/terminal-setup` | Configure your terminal so `Shift+Enter` inserts newlines cleanly |
| `/telemetry` | Inspect or change telemetry & optional transcript-sharing preferences |
| `/feedback`, `/support` | Send product feedback or prefill diagnostics for support |
| `/version`, `/changelog`, `/notifications` | Inspect version info, release notes, and announcements |
| `/update`, `/reload`, `/restart`, `/rebuild` | Update the binary or hot-reload the daemon |
| `/help`, `/?`, `/commands` | Browse built-in slash command help |

## Next

Next: [RayuCode Desktop →](./08-desktop-app.md)
