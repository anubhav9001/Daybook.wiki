# Keyboard Shortcuts

Every action in Daybook can be reached from the keyboard. These shortcuts are verified against the shipped source.

## Global (anywhere in the app)

| Shortcut | Action |
|---|---|
| `Ctrl` + `,` | Open **Settings** |
| `Ctrl` + `F` | Jump to **Search mail** |
| `Ctrl` + `Q` | **Quit Daybook completely** (also exits the system-tray background process) — new in 0.6.0 |
| `F5` | **Refresh** mail and calendar |
| `F1` | Open **Help topics** |
| `Escape` | Close the current dialog, menu, or snooze popover |

## Navigation

| Shortcut | Action |
|---|---|
| `Tab` | Move to the next control |
| `Shift` + `Tab` | Move to the previous control |
| `Left` / `Right` arrow | Move between inbox tabs |
| `Enter` or `Space` | Activate the focused button or link |
| `H` or `3` (NVDA / JAWS) | Jump between sender headings in a mail list — new in 0.6.0 |

## Inside a Move to… or Snooze menu

Both menus follow the WAI-ARIA menu pattern (0.6.0).

| Shortcut | Action |
|---|---|
| `Enter` / `Space` / `ArrowDown` / `ArrowUp` on the trigger | Open the menu; focus the first option |
| `ArrowDown` / `ArrowUp` inside | Cycle through options |
| `Home` / `End` | Jump to the first or last option |
| `Escape` | Close and return focus to the trigger |
| `Tab` | Exit the menu |

## Zoom and window

| Shortcut | Action |
|---|---|
| `Ctrl` + `=` | Zoom in |
| `Ctrl` + `-` | Zoom out |
| `Ctrl` + `0` | Reset zoom |
| `F11` | Toggle full-screen |

## Documentation site shortcuts

These apply to <https://anubhav9001.github.io/Daybook/>:

| Shortcut | Action |
|---|---|
| Focus a code block, then `Enter` or `Space` | Copy code to clipboard; screen reader announces "Code copied to clipboard" |
| `Ctrl` + `C` (with text selected) | Copy selection |
| Focus the search field, type | Live search; `↓`/`↑` arrows to move, `Enter` to open, `Esc` to close |

## Security guarantees for shortcuts

Every shipped shortcut respects these rules — if any one of them is ever broken, treat it as a security issue:

- No shortcut sends mail
- No shortcut bypasses the OAuth consent screen
- No shortcut writes files outside the app's own cache
- No shortcut calls a cloud AI provider without the per-provider consent you have given in Settings
- Daybook registers **no** system-wide `globalShortcut`s; shortcuts only fire when the Daybook window is focused

See [Security Policy](https://github.com/anubhav9001/Daybook/blob/main/SECURITY.md).
