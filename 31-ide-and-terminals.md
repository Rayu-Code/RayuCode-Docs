# 31. IDEs & terminals

Rayu gives you native editor integrations alongside fast terminal support:

- **[RayuCode Desktop](./08-desktop-app.md)** — standalone Electron app sharing
  your local daemon, sessions, skills, and MCP configuration.
- **[VS Code extension](./17-vscode-extension.md)** (`RayuCode.rayucode`) —
  native VS Code workspace sidebar, chat tabs, auto-opening Swarm view, and
  Source Control diff integration.
- **ACP adapters (`rayu acp`)** — standard stdio Agent Client Protocol integration
  for **Zed**, **JetBrains IDEs**, **Neovim**, and other ACP-compatible hosts.
- **Claude bridges (`--claude-code` / `--claude-app`)** — route Anthropic's
  Claude Code CLI or Claude Desktop through your Rayu account and models.

See [Remote SSH, ACP & bridges](./11-remote-ssh-and-bridges.md) for setup guides
covering ACP, SSH (`rayu --ssh`), and Claude bridges.

---

## Connecting Zed, JetBrains, and Neovim with `rayu acp`

Any editor or plugin implementing the **Agent Client Protocol (ACP)** can drive
Rayu over stdio JSON-RPC by launching:

```bash
rayu acp --profile extended
```

Supported compatibility profiles:

| Flag | Exposed capabilities |
|---|---|
| `--profile standard` | Core ACP prompt/response and workspace capabilities |
| `--profile extended` | Adds richer tool and session extensions |
| `--profile full` | Exposes full Rayu daemon capabilities over ACP |

ACP sessions connect to the shared daemon so they reuse your `~/.rayu` auth,
sessions, [MCP servers](./27-mcp.md), and [skills](./26-skills-and-plugins.md).

---

## Terminals that work best

Rayu runs inside any ANSI terminal emulator and adapts automatically to screen
width and color depth:

| Feature | Recommended terminals |
|---|---|
| `Shift+Enter` newlines & enhanced keys | iTerm2, Kitty, WezTerm, Ghostty, VS Code integrated terminal, Windows Terminal |
| Truecolor themes & crisp Unicode / Khmer rendering | Kitty, WezTerm, Ghostty, iTerm2, Windows Terminal, modern GNOME Terminal |
| Session persistence across disconnects | `tmux` (optional — Rayu's daemon already keeps sessions running after quit) |

---

## Fixing `Shift+Enter` newlines

If `Shift+Enter` sends your prompt instead of adding a newline, run:

```text
/terminal-setup
```

Rayu configures key reporting for supported terminals automatically. In any
terminal without enhanced key support, `Alt+Enter` or a trailing `\` followed
by `Enter` always inserts a newline cleanly.

If a terminal or multiplexer steals an `Alt` or `Ctrl` shortcut, run `/keys` (or
`/keys refresh`) inside the TUI to diagnose conflicting keybindings.

---

## `tmux` and nested terminals

- Set `set -g extended-keys on` (and `set -as terminal-features 'xterm*:extkeys'`)
  in `~/.tmux.conf` if `Shift+Enter` or modified keys behave unexpectedly inside
  `tmux`.
- Because Rayu separates its lightweight TUI client from the background daemon,
  closing a terminal does **not** kill background subagents or Orchestrator runs —
  reattach anytime with `rayu --resume`.

---

## Clipboard & image pasting

- **macOS / Windows:** Clipboard text and image pasting (`Ctrl+V` / `Alt+V`)
  work out of the box (multi-file clipboard paste works cleanly in Windows
  Terminal too).
- **Linux Wayland:** Install `wl-clipboard`.
- **Linux X11 / WSL:** Install `xclip`.

## Next

Next: [Remote SSH, ACP & bridges →](./11-remote-ssh-and-bridges.md)
