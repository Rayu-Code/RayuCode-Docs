# 11. Remote SSH, ACP & bridges

Rayu meets you wherever your code runs — on remote SSH servers, inside third-party
ACP editors, inside Anthropic's Claude Code or Claude Desktop apps, or tending to
your repository quietly in the background.

---

## Native SSH remote sessions (`rayu --ssh`)

When your codebase or GPUs live on another machine, run Rayu's fast terminal UI
locally while keeping files, tools, model credentials, and execution on the
remote host:

```bash
rayu --ssh dev --remote-working-dir /srv/my-app
rayu --ssh dev --resume session_remote_id
```

- Uses your existing OpenSSH config (`dev` alias or `user@hostname`) and verified
  host keys (never prompts interactively at the SSH layer).
- Pass `--ssh-binary /path/to/rayu` if the remote executable is outside `PATH`,
  or `--ssh-server-socket` for an isolated daemon socket.
- **Survives disconnects:** Active turns continue on the remote server if your
  laptop sleeps or disconnects (`continue_on_disconnect`); reattaching refreshes
  remote history and live stream events.

### Authenticating on a remote SSH host

Inside the attached SSH TUI, `/login` detects whether the remote host needs
authentication:

- Sign in directly via browser OAuth / QR code (`/login` or `rayu login --no-browser`),
  with tokens stored privately on the remote host (`0600`).
- Or choose an explicit **one-time credential import** (`Yes` confirmation
  required; `No` is selected by default) to copy your local Rayu-managed OAuth
  login securely over SSH stdin without writing tokens to shell history or chat.

### Commands over SSH

- Server state commands (`/model`, `/activity`, `/btw`, `/todos`, `/agents`,
  `/poke`, `/plan`, `/compact`, `/clear`, `/rewind`, `/git`) target the remote
  daemon and workspace directly.
- Display commands (`/theme`, `/keys`, `/terminal-setup`, `/version`) stay local
  to your terminal.
- Host-local-only commands such as `/telegram-bot` and nested `/ssh` fail
  closed over SSH rather than silently acting on your laptop.

### Moving sessions between workstation and cloud (`rayu cloud`)

Need to start locally on your laptop, move a live session to a remote host, and
merge its git changes back later? See [`rayu cloud`](./06-cli-reference.md#rayu-cloud):

```bash
rayu cloud move --host dev --attach
rayu cloud status --session <id>
rayu cloud return --session <id> --attach   # brings transcript + 3-way git merge back
```

---

## Connect external editors with ACP (`rayu acp`)

Rayu implements the **Agent Client Protocol (ACP)** over stdio JSON-RPC so
ACP-compatible editors (**Zed**, **JetBrains IDEs**, **Neovim**) can use your
local Rayu daemon, account, skills, and MCP servers:

```bash
rayu acp --profile standard   # core ACP spec
rayu acp --profile extended   # extra session and tool extensions
rayu acp --profile full       # full Rayu daemon capability surface
```

Configure `rayu acp --profile extended` as your editor's ACP agent command.

---

## Use Claude Code & Claude Desktop with Rayu

Already have Anthropic's **Claude Code CLI** or **Claude Desktop** installed and
want them backed by your Rayu account and full model catalog? Rayu runs a
loopback Anthropic-compatible bridge on your local daemon (never exposing bridge
tokens to disk or logs):

### From your shell (`--claude-code`, `--claude-app`)

```bash
rayu --claude-code                    # launch `claude` CLI against Rayu's bridge
rayu --claude-code -m deepseek-v4-pro # preselect a model from your Rayu catalog
rayu --claude-app                     # configure & launch Claude Desktop (macOS/Windows)
rayu --claude-app-restore             # restore Claude Desktop back to 1p Anthropic
```

Pass `-y` / `--yes` to skip interactive launch confirmations, or `-- ...` after
`--claude-code` to forward extra flags verbatim to `claude`.

Inside Claude Code, `/model` displays your live Rayu catalog. On Claude Desktop,
Rayu uses a managed third-party profile with five fixed slots for non-Claude
models (configurable via `[claude_bridge.desktop_routes]` in `config.toml`) plus
passthrough for Claude-named gateway models.

### Guided setup inside chat (`/claude-code`, `/claude-desktop`)

Across **CLI/TUI**, **RayuCode Desktop**, and **VS Code**, you can also type:

```text
/claude-code [restore | <model>]
/claude-desktop [restore]
```

These guided commands configure direct `https://gateway.rayucode.com/anthropic`
routing (using `RAYU_API_KEY`) or local bridge profiles, and restore defaults
cleanly on request.

---

## Ambient background mode

**Ambient mode** is an opt-in background agent loop (disabled by default) that
tends auto-memory, checks recent sessions, and handles safe maintenance or
proactive fixes on dedicated `ambient/` git branches — while automatically pausing
whenever you are active in a session (`pause_on_active_session = true`).

Enable it in `~/.rayu/config.toml`:

```toml
[ambient]
enabled = true
min_interval_minutes = 5
max_interval_minutes = 120
pause_on_active_session = true
proactive_work = true
work_branch_prefix = "ambient/"
```

Control and review ambient runs from the CLI:

```bash
rayu ambient status
rayu ambient log
rayu ambient trigger
rayu ambient stop
rayu permissions          # approve or deny pending ambient permission requests
```

## Next

Next: [Media generation →](./32-media-generation.md)
