# 10. Troubleshooting

Most issues resolve in under a minute once you know which process (CLI, Desktop,
VS Code, or shared daemon) holds the state. Start with these fast diagnostics:

```bash
rayu version
rayu auth status
rayu auth doctor --validate
rayu api-bridge --help
```

---

## Sign-in, tokens, and API keys

### "Authentication required" or expired session

1. Sign in again for your surface:
   - **CLI:** run `rayu login` (or `rayu login --no-browser` over SSH / headless boxes).
   - **Desktop app:** open **Settings → Account & Usage** or click **Sign in**.
   - **VS Code:** run **Rayucode: Sign in to Rayu** from the Command Palette.
2. Each surface stores its own Rayu sign-in file (`~/.rayu/rayu-auth.json`,
   `~/.rayu/auth/desktop.json`, `~/.rayu/auth/vscode.json`). Signing out in one
   does not sign out the others.
3. Run `rayu auth doctor --validate` to verify refresh tokens and reachability to
   `https://api.rayucode.com` and `https://gateway.rayucode.com`.

### `RAYU_API_KEY` rejected or model returns `403`

- API keys (`rayu_sk_live_…`) require a **Pro, Plus, Max**, or eligible team plan.
  Free and Basic plans sign in via OAuth (`rayu login`) instead.
- Check whether the key has an **`allowedModels`** restriction in
  **Dashboard → API Keys** (`https://rayucode.com/dashboard/api-keys`).
- If stored on disk, check `~/.config/rayucode/rayu.env` (permissions `0600`) for
  typos or trailing quotes.
- Verify live access directly:

```bash
curl https://gateway.rayucode.com/v1/models \
  -H "Authorization: Bearer $RAYU_API_KEY"
```

---

## Model list looks outdated or missing a model

Rayu fetches model catalogs live from the gateway and falls back to the last good
cached catalog when offline.

- Inside TUI, run `/refresh-model-list`.
- From the shell, run `rayu model list --verbose`.
- If a model exists on a higher plan tier than your active subscription, it is
  hidden until you switch plans or teams. See [Subscription plans](./18-subscription-plans.md).

---

## Daemon / binary version mismatch after updating

Because CLI, Desktop, and VS Code share one background daemon, updating a binary
while an old daemon is running can leave stale workers behind.

```bash
rayu server reload           # gracefully hand live sessions to the new binary
rayu server reload --force   # reload immediately if idle handoff stalls
rayu server stop --force     # stop a wedged daemon cleanly (drops live sessions)
```

Verify which binary `rayu` runs on your `PATH`:

```bash
which rayu
readlink -f ~/.rayu/builds/shared-server/rayu 2>/dev/null || true
```

On Linux and macOS, ensure `~/.local/bin` appears **before** `~/.cargo/bin` and
any old npm global directory (`npm uninstall -g @rayu-dev/rayu-cli` if legacy v2
shadows `rayu`).

---

## `Shift+Enter` sends instead of inserting a newline

Run inside the TUI:

```text
/terminal-setup
```

That configures supported terminals (iTerm2, Kitty, WezTerm, Ghostty, VS Code,
Windows Terminal) so `Shift+Enter` sends a modified sequence. As a universal
fallback in any terminal, type `Alt+Enter`, or end a line with `\` then `Enter`.

If another shortcut conflicts with macOS or tmux, run `/keys` (or `/keys refresh`)
to inspect terminal keybinding conflicts.

---

## Image paste (`Ctrl+V` / `Alt+V`) does nothing on Linux or WSL

Install the system clipboard helper for your display server:

```bash
# Wayland
sudo apt install wl-clipboard

# X11
sudo apt install xclip
```

---

## Desktop App or VS Code cannot connect to daemon

1. Check shared daemon sockets (`$XDG_RUNTIME_DIR/rayu-api.sock` on Linux,
   `~/.rayu/runtime/` on macOS, named pipe `\\.\pipe\rayu-api` on Windows).
2. In **VS Code**, run **Rayucode: Runtime Doctor** from the Command Palette.
   Note that when connected to an already-running shared daemon started by CLI or
   Desktop, Runtime Doctor intentionally displays `Shared` ownership rather than
   owning the PID itself.
3. In **Desktop**, open **Settings → Connections & Daemon** to check ping
   latency and restart or recover the daemon bridge.
4. Set `RAYU_BINARY=/path/to/rayu` (or `rayucode.binaryPath` in VS Code) only if
   you want to pin a custom binary path.

---

## Telegram bot silent or "linked — not listening"

```bash
rayu telegram status
```

- **"Linked — not listening" / daemon offline:** start `rayu` or `rayu server start`
  on the machine that owns the Telegram link.
- **"Another link already exists":** run `rayu telegram disconnect` or re-pair
  with `rayu telegram link --replace-existing`.
- **Expired pairing link:** pairing codes expire after 10 minutes; run
  `rayu telegram link` again.

---

## Still stuck? Collect diagnostics

- Generate a support payload or diagnostics bundle: run `/support` in the TUI or
  `rayu auth doctor --json`.
- Submit feedback or bug details cleanly with `/feedback`.
- Reach support on Telegram (<https://t.me/rayucode>) or `rayucode@gmail.com`, or
  browse the [Documentation index](./README.md).
