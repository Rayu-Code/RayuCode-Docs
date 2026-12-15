# 1. Installation

RayuCode gives you three ways to work with one shared AI coding engine:

- **Rayu CLI & Terminal UI (`rayu`)** — a single native Rust binary for Linux,
  macOS, and Windows (x86_64 and aarch64), published with verified `SHA256SUMS`
  checksums at [`Choeng-Rayu/rayucode-v2`](https://github.com/Choeng-Rayu/rayucode-v2).
- **RayuCode Desktop** — standalone macOS, Windows, and Linux GUI app powered by
  the same shared local `rayu` engine. See [RayuCode Desktop](./08-desktop-app.md).
- **RayuCode for VS Code (`RayuCode.rayucode`)** — native VS Code extension that
  auto-downloads and updates the `rayu` binary on first launch. See
  [VS Code extension](./17-vscode-extension.md).

Because CLI, Desktop, and VS Code share one daemon on your machine (`rayu serve`
/ `rayu api-bridge`), your sessions, skills, MCP servers, and configuration stay
in sync automatically.

---

## One command, any machine

Run the installer for the CLI/TUI binary (no Node, npm, or root privileges
required). Every script verifies the binary against the release's `SHA256SUMS`
before installing it.

**macOS & Linux:**

```bash
curl -fsSL https://rayucode.com/install | bash
```

Installs to `~/.rayu/builds/stable/rayu` and links `~/.local/bin/rayu` (plus
bundled `ripgrep` so workspace search works immediately).

**Windows (PowerShell):**

```powershell
irm https://rayucode.com/install.ps1 | iex
```

Installs to `%LOCALAPPDATA%\rayu\builds\stable\rayu.exe` and links
`%LOCALAPPDATA%\rayu\bin\rayu.exe` (added to your user `PATH`), or under
`$RAYU_HOME\builds` if `RAYU_HOME` is set.

**RayuCode Desktop:**

```bash
# macOS / Linux
curl -fsSL https://rayucode.com/desktop | bash
```

```powershell
# Windows (PowerShell)
irm https://rayucode.com/install-desktop.ps1 | iex
```

You can also download Desktop installers directly from
<https://rayucode.com/download> or
[`Choeng-Rayu/rayucode-app` Releases](https://github.com/Choeng-Rayu/rayucode-app/releases).

### After installing the CLI

1. Open a new terminal so `PATH` reloads, and verify the binary:

```bash
rayu version
```

2. On Linux or macOS, ensure `~/.local/bin` comes **before** `~/.cargo/bin` or
   old npm global directories in `PATH`. Check with `which rayu`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

3. On Windows, if Windows SmartScreen prompts when running an unsigned preview or
   direct executable download, verify the checksum from `SHA256SUMS` or install
   Desktop via the **Microsoft Store** when published.

4. If a legacy Node v2 install (`@rayu-dev/rayu-cli` / `rayu-legacy`) is still
   shadowing your `PATH`, remove the old npm package so the native binary wins:

```bash
npm uninstall -g @rayu-dev/rayu-cli
```

---

## Where files live on disk

| Path (Linux / macOS) | Path (Windows) | Purpose |
|---|---|---|
| `~/.local/bin/rayu` | `%LOCALAPPDATA%\rayu\bin\rayu.exe` | Launcher symlink / shim on `PATH` |
| `~/.rayu/builds/stable/rayu` | `%LOCALAPPDATA%\rayu\builds\stable\rayu.exe` | Stable release binary |
| `~/.rayu/builds/versions/<ver>/` | `%LOCALAPPDATA%\rayu\builds\versions\<ver>\` | Unified immutable version store shared by CLI, Desktop, and VS Code |
| `~/.rayu/config.toml` | `%USERPROFILE%\.rayu\config.toml` | Main TOML configuration |
| `~/.rayu/rayu-auth.json` | `%USERPROFILE%\.rayu\rayu-auth.json` | CLI Rayu account credentials (`0600`) |
| `~/.rayu/auth/{desktop,vscode}.json` | `%USERPROFILE%\.rayu\auth\{desktop,vscode}.json` | Independent Desktop & VS Code Rayu sign-in files |
| `~/.config/rayucode/rayu.env` | `%APPDATA%\rayu\config\rayucode\rayu.env` | Stored `RAYU_API_KEY` and `RAYU_FALLBACK_MODEL` |
| `~/.rayu/sessions/` | `%USERPROFILE%\.rayu\sessions\` | Saved conversation transcripts |

---

## Updating and release channels

Release builds check for updates automatically in the background (with
SHA-256 verification and idle daemon reload so running sessions keep going).

To update manually or switch between `stable` and `preview` channels:

```bash
rayu update                     # update on current channel
rayu update --channel preview   # opt into preview releases
rayu update --channel stable    # switch back to stable releases
```

You can also run `/update` inside an active TUI session, pass `--no-update` for
a single command, or set `update_channel = "preview"` in `~/.rayu/config.toml`.
The VS Code extension checks for `rayu` engine updates automatically on startup
and every hour.

---

## Linux and WSL clipboard setup

To paste images from your clipboard (`Ctrl+V` / `Alt+V`) on Linux:

- **Wayland:** install `wl-clipboard` (`sudo apt install wl-clipboard`)
- **X11:** install `xclip` (`sudo apt install xclip`)
- **WSL:** install `xclip` or copy via Windows clipboard forwarding

---

## Uninstalling

To remove the CLI binary and its managed downloads:

```bash
# macOS / Linux
rm -f ~/.local/bin/rayu
rm -rf ~/.rayu/builds ~/.rayu/builds-lock
```

```powershell
# Windows (PowerShell)
Remove-Item "$env:LOCALAPPDATA\rayu\bin\rayu.exe" -Force -ErrorAction SilentlyContinue
Remove-Item "$env:LOCALAPPDATA\rayu\builds" -Recurse -Force -ErrorAction SilentlyContinue
```

Remove `~/.rayu` (`%USERPROFILE%\.rayu`) and `~/.config/rayucode` as well if you
want to delete saved sessions, auth files, and configuration.

---

## Building from source

Public builds are compiled with Rust (`cargo`) from
[`Choeng-Rayu/rayucode-v2`](https://github.com/Choeng-Rayu/rayucode-v2):

```bash
git clone https://github.com/Choeng-Rayu/rayucode-v2.git
cd rayucode-v2
cargo build --release --bin rayu
```

To build RayuCode Desktop or the VS Code extension from source, see
[`Choeng-Rayu/rayucode-app`](https://github.com/Choeng-Rayu/rayucode-app).

## Next

Next: [Quickstart →](./02-quickstart.md)
