# 6. CLI reference

```text
rayu [OPTIONS] [COMMAND]
```

Running `rayu` with no subcommand opens the interactive terminal UI (TUI) in the
current directory.

---

## Global options

| Flag | Meaning |
|---|---|
| `-p`, `--provider <ID>` | Initial provider (public builds default to `rayu`; `-p` is `--provider`, not print) |
| `-m`, `--model <ID>` | Initial model id from `rayu model list` |
| `-r`, `--resume [ID]` | Resume a saved session by id/short name, or open the session picker |
| `-C`, `--cwd <DIR>` | Working directory for the local client process |
| `--server-cwd <DIR>` | Remote working directory sent to the daemon when using `--socket` |
| `--socket <PATH>` | Custom daemon Unix socket path / named pipe instead of the shared daemon |
| `--ssh <HOST>` | Attach the local TUI to a persistent daemon on a remote SSH host |
| `--ssh-binary <PATH>` | Remote `rayu` executable name or literal path (requires `--ssh`) |
| `--ssh-server-socket <PATH>` | Remote daemon socket override for isolated SSH daemons (requires `--ssh`) |
| `--profile <PROFILE>` | Built-in tool profile: `full`, `coding`, `acp`, `minimal`/`lite`, or `none` |
| `--tools <LIST>` | Explicit comma-separated allowlist of built-in tools (`*` or `all` for full toolset) |
| `--disable-tools <LIST>` | Comma-separated built-in tools to hide after applying the profile |
| `--no-tools` | Hide all built-in tools unless opted back in via `--tools` or `[tools].enabled` |
| `--mcp-tools <MODE>` | MCP tool exposure mode: `auto`, `eager`, or `deferred` |
| `--mcp-deferred-threshold <N>` | Token threshold at which `--mcp-tools=auto` switches to deferred exposure |
| `--claude-code` | Launch Anthropic's `claude` CLI routed through Rayu's local Anthropic bridge |
| `--claude-app` | Point Claude Desktop at Rayu's local bridge and open/restart it (macOS/Windows) |
| `--claude-app-restore` | Restore Claude Desktop's first-party Anthropic profile |
| `-y`, `--yes` | Automatically confirm prompts during bridge setup (`--claude-code`, `--claude-app`) |
| `--` followed by `<ARGS>` | Pass trailing arguments verbatim to `claude` (requires `--claude-code`) |
| `--no-update` | Skip the automatic background update check for this command |
| `--auto-update` | Enable auto-update when a newer release is available |
| `--no-selfdev` | Disable auto-detection of a `rayucode-v2` source checkout |
| `--trace` | Log tool inputs/outputs and token usage to stderr |
| `-q`, `--quiet` | Suppress non-error CLI and status output in scripts |
| `--debug-socket` | Enable debug socket broadcasting live TUI state changes |
| `--licenses` | Print bundled third-party software licenses and notices |

Global launch flags (`--claude-code`, `--claude-app`, `--claude-app-restore`)
cannot be combined with subcommands. Run `rayu --help` to inspect exact build flags.

---

## Core session & scripting commands

### `rayu run`

Run a single prompt headlessly and exit (replaces legacy v2 `-p` / `--print`):

```bash
rayu run "explain why cargo test failed"
rayu run --json "list all public structs in src/"
rayu run --ndjson "run the test suite and fix any broken assertions"
```

| Flag | Meaning |
|---|---|
| `--json` | Emit one JSON result object at completion (text, usage, credits) |
| `--ndjson` | Stream newline-delimited JSON events (`delta`, `tool`, `result`) while running |

See [Headless & CI](./30-headless-and-ci.md) for schemas and scripting examples.

### `rayu repl`

Run an interactive line-by-line prompt loop without full-screen terminal chrome.

### `rayu attach`

Attach the TUI to an already-running daemon or session (`--socket`).

### `rayu session`

```bash
rayu session rename <SESSION> <NAME> [--json]
rayu session rename <SESSION> --clear [--json]
```

### `rayu replay`

```bash
rayu replay <SESSION> [--swarm] [--export] [--speed 1.5] [--timeline file.json]
rayu replay <SESSION> --auto-edit [--video [out.mp4]] [--cols 120] [--rows 40] [--fps 60]
```

Plays back saved sessions (or synchronized multi-pane swarms with `--swarm`),
exports JSON timelines, or renders an MP4 video walkthrough.

---

## Authentication, accounts & models

### `rayu login` and `rayu logout`

```bash
rayu login                  # interactive browser sign-in
rayu login --qr             # show QR code and sign-in URL (ideal over SSH)
rayu login --print-auth-url # scriptable login step 1
rayu login --callback-url "http://127.0.0.1:.../callback?..."
rayu login --auth-code <CODE>
rayu logout                 # clear Rayu OAuth session, saved API key, and catalogs
rayu logout rayu-api        # clear only saved RAYU_API_KEY while keeping OAuth
```

### `rayu account`

```bash
rayu account login [--no-browser] [--print-auth-url] [--callback-url <URL>]
rayu account status [--json]
rayu account manage         # open dashboard in browser
rayu account logout
```

### `rayu auth` and `rayu auth-test`

```bash
rayu auth status [--json]
rayu auth doctor [PROVIDER] [--validate] [--json]
rayu auth-test [--no-smoke] [--no-tool-smoke] [--json]
```

`rayu auth import --stdin --json` is also used internally by `rayu --ssh` for
explicit one-time local credential transfer over an encrypted SSH channel.

### `rayu model` and `rayu provider`

```bash
rayu model list [--json] [--verbose]
rayu provider list [--json]
rayu provider current [--json]
rayu provider-test-coverage [PROVIDER] [MODEL]
```

Public releases ship with the unified `rayu` provider (`https://gateway.rayucode.com`),
so new models added to your account plan appear automatically in `rayu model list`
and `/model`.

### `rayu usage`

```bash
rayu usage [--json]
```

Shows remaining plan credits, 5-hour/weekly pacing windows, and pay-as-you-go
balance.

---

## Daemon, IDE & bridge commands

### `rayu server` and `rayu serve`

Manage the shared background daemon (`rayu serve`):

```bash
rayu server start [--json]
rayu server status
rayu server reload [--force]   # hand live sessions to an updated binary safely
rayu server stop [--force]     # terminate daemon (drops active runs)
rayu server promote            # promote a selfdev canary build
rayu server keepalive
```

`rayu serve` accepts `--server-name <NAME>` and `--product <cli|vscode|desktop>`
when running an isolated daemon instance.

### `rayu api-bridge` (alias `rayu api`)

Serve the local JSON-RPC harness API consumed by `@rayu-dev/rayucode-sdk`,
RayuCode Desktop, and RayuCode for VS Code:

```bash
rayu api-bridge --api-socket <PATH> [--product cli|vscode|desktop]
rayu api-bridge --stdio                # single IPC connection over stdin/stdout (Unix)
```

In protocol `v1.21+`, CLI, Desktop, and VS Code attach to the single shared
`rayu-api.sock` (`\\.\pipe\rayu-api` on Windows) and pass per-connection
`Hello.product` (`"cli"`, `"desktop"`, `"vscode"`) to keep OAuth sessions separate
while sharing live session updates.

### `rayu acp`

Run Rayu as a stdio Agent Client Protocol (ACP) adapter for editors such as Zed,
JetBrains IDEs, and Neovim:

```bash
rayu acp [--profile standard|extended|full] [--product <NAME>]
```

See [IDEs & terminals](./31-ide-and-terminals.md) and
[Remote SSH, ACP & bridges](./11-remote-ssh-and-bridges.md).

---

## Skills, MCP & memory

### `rayu skills`

List, install, or toggle [Agent Skills](./26-skills-and-plugins.md):

```bash
rayu skills list [--json]
rayu skills install <SOURCE> [--skill <NAME>] [--project] [--json]
rayu skills enable <NAME>
rayu skills disable <NAME>
```

`<SOURCE>` accepts endorsed catalog aliases (`obsidian`), docs URLs
(`https://obsidian.md/help/connectors`), endorsed skill names
(`obsidian-markdown`), or GitHub repositories (`owner/repo`). Pass `--project` to
install into `./.rayu/skills` instead of `~/.rayu/skills`.

### `rayu mcp`

```bash
rayu mcp list [--json]
rayu mcp test <SERVER>
rayu mcp login <SERVER> [--no-browser]
rayu mcp logout <SERVER>
```

Define servers in `~/.rayu/mcp.json`, `./.mcp.json`, or `./.rayu/mcp.json`. See
[MCP servers](./27-mcp.md).

### `rayu memory`

```bash
rayu memory stats
rayu memory list [-s project|global|all] [-t <TAG>]
rayu memory search "<QUERY>" [--semantic]
rayu memory export <OUT.json> [-s project|global|all]
rayu memory import <IN.json> [-s project|global] [--overwrite]
```

See [Memory & project instructions](./25-memory-and-project-instructions.md).

---

## Remote sessions & cloud

### `rayu cloud`

Move live sessions or mirror repositories between your workstation and a remote
SSH host (default target from `$RAYU_CLOUD_HOST`, or pass `--host <SSH_ALIAS>`):

```bash
rayu cloud move --host <ALIAS> [--session <ID>] [--include-session <ID>] [--session-only] [--allow-active] [--dry-run] [--attach] [--json]
rayu cloud return [--session <ID>] [--host <ALIAS>] [--refs-only] [--keep-local-auth] [--attach] [--json]
rayu cloud where [--session <ID>] [--json]
rayu cloud fork [--session <ID>] [--prompt "<TASK>"] --host <ALIAS> [--json]
rayu cloud send --session <ID> "<MESSAGE>" [--json]
rayu cloud status --session <ID> [--messages 6] [--json]
rayu cloud wait --session <ID> [--timeout 1800] [--json]
rayu cloud logs --session <ID> [--lines 200]
rayu cloud attach [--session <ID>]
rayu cloud replace --host <ALIAS> [--yes] [--dry-run] [--json]
rayu cloud problems [--limit 5] [--json]
rayu cloud doctor [--host <ALIAS>] [--json]
```

### `rayu telegram`

```bash
rayu telegram link [--botfather] [--replace-existing]
rayu telegram status
rayu telegram disconnect [--local-only]
rayu telegram uninstall <status|enable|disable>
```

See [Telegram bot](./16-telegram.md).

### `rayu pair`

Pair or revoke web/mobile remote clients:

```bash
rayu pair                   # generate pairing code
rayu pair --list            # list paired devices
rayu pair --revoke <TARGET> # revoke a paired device by name or ID
```

---

## Background automation, companion & updates

### Ambient mode

Enable `[ambient] enabled = true` in `~/.rayu/config.toml` to run an opt-in
background agent loop (pauses whenever interactive sessions are active):

```bash
rayu ambient status
rayu ambient log
rayu ambient trigger
rayu ambient stop
rayu permissions            # review pending ambient permission requests
```

### `rayu companion` and desktop helpers

```bash
rayu companion [--status] [--no-voice] [--no-lid] [--no-open] [--no-spawn-terminal]
rayu dictate [--type]
rayu transcript [<TEXT>] [--mode send|append|replace] [--session <ID>]
rayu browser [setup|status|detect] [firefox|chrome|chromium|edge|brave|safari]
rayu setup-hotkey [--uninstall]
rayu setup-launcher
rayu menubar [--once|--json]
rayu restart <save|restore|...>
```

### `rayu telemetry`

```bash
rayu telemetry status [--json]
rayu telemetry enable
rayu telemetry disable
```

See [Telemetry & privacy](./09-telemetry-and-privacy.md) for what is and isn't
sent and hard env opt-outs (`RAYU_NO_TELEMETRY=1`, `DO_NOT_TRACK=1`).

### `rayu update`, `rayu version`, and `rayu self-dev`

```bash
rayu version [--json]
rayu update [--channel stable|preview]
rayu self-dev [--build]     # maintainer/source-checkout canary workflow
```

## Next

Next: [Slash commands →](./07-slash-commands.md)
