# AI Apps Deeplinks (macOS)

A reference catalog of custom URL schemes (`claude://`, `codex://`, `antigravity://`, `antigravity-ide://`) and universal links extracted from the macOS desktop bundles of **Claude Desktop**, **Codex / ChatGPT Desktop**, and **Antigravity**.

> **Note:** Many of these routes are undocumented upstream behavior. App updates can add, rename, or remove schemes and paths without notice. Every document records the exact app version and bundle SHA-256 it was inspected against.

## Catalog

| App | Version Tested | Bundle ID | URL Schemes | Reference |
|---|---|---|---|---|
| **Claude Desktop** | `6.28899.6` | `com.anthropic.claudefordesktop` | `claude://`, `msauth.com.anthropic.claudefordesktop://` | [claude-deeplinks.md](./claude-deeplinks.md) |
| **Codex / ChatGPT Desktop** | `26.1111.71025` (build `28661`) | `com.openai.codex` | `codex://`, `http://`, `https://` | [codex-deeplinks.md](./codex-deeplinks.md) |
| **Antigravity** (+ IDE) | `2.36.0` (IDE `2.8.0`) | `com.google.antigravity` (`com.google.antigravity-ide`) | `antigravity://`, `antigravity-ide://` | [antigravity-deeplinks.md](./antigravity-deeplinks.md) |

## Quick Examples (macOS)

```bash
# Claude Desktop
open "claude://claude.ai/epitaxy/sessions"       # Active / Archived Claude Code sessions list
open "claude://code/needs-input"                 # Jump to the first session waiting for approval
open "claude://code/continue?session=last"       # Continue last Claude Code session
open "claude://claude.ai/epitaxy/search"         # Search Claude Code sessions

# Codex / ChatGPT Desktop
open "codex://threads/new"                       # Start a new Codex thread
open "codex://automations"                       # Open Automations list
open "codex://skills"                            # Open Skills view
open "codex://settings/connections"              # Open Connections settings

# Antigravity / Antigravity IDE
open "antigravity://oauth-success"               # Focus Antigravity / refresh auth state
open "antigravity-ide://file/path/to/project"    # Open a folder or file in Antigravity IDE
```

## Binding to Keyboard Shortcuts & Siri

These deeplinks pair well with:
- **Hammerspoon (`~/.hammerspoon/init.lua`):** bind global hotkeys or unused function keys (`F18`, `F19`) to `hs.urlevent.openURL("claude://claude.ai/epitaxy/sessions")`.
- **QMK / VIA / Keychron Launcher:** map an unused key (e.g. `F3` / `F4`) to a key combo or `F18` / `F19` to jump straight to your active sessions.
- **macOS Shortcuts / Siri:** create a 1-action *Open URLs* shortcut named *"Claude Sessions"* pointing to `claude://claude.ai/epitaxy/sessions` for voice activation (*"Hey Siri, Claude Sessions"*).

## License

MIT — see [LICENSE](./LICENSE).
