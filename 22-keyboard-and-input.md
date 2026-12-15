# 22. Keyboard & input

Shortcuts below are for the interactive terminal UI (`rayu`). For Desktop app
bindings see [RayuCode Desktop](./08-desktop-app.md); for IDE bindings see
[VS Code extension](./17-vscode-extension.md).

Run `/keys` (or `/keys refresh`) inside the TUI to check for conflicts with
your terminal emulator, tmux, or OS global shortcuts, and `/hotkeys` to view
personal usage.

---

## Sending

| Key | Does |
|-----|------|
| `Enter` | Send the prompt |
| `Shift+Enter` or `Alt+Enter` | Insert a newline without sending |
| `\` then `Enter` | Universal fallback newline if `Shift+Enter` sends |
| `Ctrl+Enter` / `Cmd+Enter` | Use the opposite send mode (queue vs steer) while a turn is running |
| `Ctrl+Tab` / `Ctrl+T` | Toggle queue vs steer mode (`queue` waits until turn ends; `steer` sends now) |
| `Ctrl+Up` | Pull your last queued message back into the input box for editing |

If `Shift+Enter` submits instead of inserting a newline, run `/terminal-setup`
to configure your terminal automatically.

---

## Stopping and clearing

| Key | Does |
|-----|------|
| `Esc` (while streaming) | Interrupt the active turn |
| `Esc` (at an empty prompt) | Open the conversation rewind selector (`/rewind`) |
| `Ctrl+C` / `Ctrl+D` | Quit the TUI (press `Ctrl+C` twice when text is in the box) |

Active background tasks and Orchestrator sessions continue running inside the
daemon after you quit; reopen them with `rayu --resume`.

---

## Editing

| Key | Does |
|-----|------|
| `Ctrl+B` / `Ctrl+F` (or `Ctrl+Left` / `Ctrl+Right`) | Move by word left / right |
| `Alt+Backspace` / `Alt+Delete` / `Ctrl+Backspace` | Delete previous word |
| `Ctrl+U` | Clear the input line |
| `Ctrl+K` | Delete from cursor to end of line |
| `Ctrl+X` | Cut the entire input line to clipboard |
| `Ctrl+S` | Stash draft prompt / pop stashed prompt back |
| `Cmd/Super+Z` | Undo edit in input |
| `Ctrl+R` | Search prompt history across sessions |
| `@` | Search and attach workspace files |
| `!` | Run a quick local shell command without starting an agent turn |
| `/` | Open slash commands and installed [skills](./26-skills-and-plugins.md) |

---

## Scrolling and navigation

| Key | Does |
|-----|------|
| `PageUp` / `PageDown` | Scroll chat viewport by page |
| `Up` / `Down` | Cycle prompt history when cursor is at top/bottom edge |
| `Alt+S` | Lock scroll position while the model streams |
| `Alt+Y` | Toggle selection / copy mode in chat |
| `Ctrl+A` / `Alt+A` | Quick-copy visible viewport + nearby context |
| `Ctrl+V` / `Alt+V` | Paste clipboard text or image |

---

## Models, modes & panels

| Key | Does |
|-----|------|
| `Shift+Tab` | Cycle permission modes (`Full Manage → Plan → Ask → Auto-edit → Orchestrator`) |
| `Ctrl+Y` | Accept post-error fallback model switch and resend (`[keybindings].fallback_switch`) |
| `Ctrl+O` (in `/model` picker) | Set selected model as default |
| `Ctrl+N` (in `/model` picker) | Toggle selected model as favorite |
| `Ctrl+Tab` / `Ctrl+Shift+Tab` (in `/model` picker) | Step through models (`model_switch_next` / `model_switch_prev`) |
| `Alt+N` | Open the Project Activity Dashboard (`/activity`) |
| `Ctrl+P` | Toggle auto-poke continuation for open todos |
| `Alt+X` | Show or dismiss the todo list card in chat |
| `Alt+R` | Open interactive file-changes review overlay (`/changes`) |
| `Alt+G` | Show recent project git commits |
| `[` / `]` (diagram focused), `+` / `-` | Zoom / resize inline Mermaid diagrams in the side panel |
| `Ctrl+Space` | Start voice input (`/voice`) |

---

## Side panel & diffs

Run `/btw <question>`, `/observe`, or `/splitview` to open the side panel,
navigate panes with `Alt+H/J/K/L`, and toggle diff layouts with
`/diff [off|inline|full|file]`.

## Next

Next: [Permissions & safety →](./23-permissions-and-plan-mode.md)
