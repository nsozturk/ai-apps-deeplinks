# Claude Desktop (macOS) — Deeplink Reference

## Inspected Build

| Field | Value |
|---|---|
| **App Path** | `/Applications/Claude.app` |
| **Version (`CFBundleShortVersionString` / `CFBundleVersion`)** | `6.28899.6` |
| **Bundle ID** | `com.anthropic.claudefordesktop` |
| **Registered URL Schemes (`CFBundleURLTypes`)** | `claude://`, `msauth.com.anthropic.claudefordesktop://` |
| **Inspected Date** | `2026-11-28` |
| **`Resources/app.asar` SHA-256** | `4407fe8e7abe8452785b327ca68a6d0393c7c924391d94bccc73feef34e4c060` |
| **Main Process Handler** | `app.asar` → `.vite/build/index.chunk-nq69RXOm.js` (`app.on("open-url")` → `_G()`) |
| **Renderer Router** | `ion-dist.asar` → `assets/v1/index-BGZ9T-YP.js` (`onHandleDeepLink`, TanStack Router) |

---

## 1. Host-Based Deeplinks (`claude://<host>/...`)

Dispatched in Electron's main process by `switch (url.host)`:

### A) Claude Code (`claude://code/...`)

| Deeplink | Query Parameters | Behavior |
|---|---|---|
| `claude://code/new` | `q` / `prompt`, `folder` (repeatable), `file` (repeatable), `source` | Opens a new Claude Code session with optional workspace folder, files, and initial prompt. |
| `claude://code/continue` | `session=last` or `session=local_<id>`, `source` | Resumes the most recent or a specific local Claude Code session. |
| `claude://code/needs-input` | `session=local_<id>` *(optional)*, `source` | Jumps directly to the first session waiting for user input/approval; falls back to `/epitaxy` when none are waiting. |
| `claude://code/search` | `source` | Opens the Code session search view (`/epitaxy/search`). |
| `claude://code/<session_id>` | `session_<...>` or `cse_<...>` | Opens a specific remote/cloud Claude Code session. |

### B) Cowork (`claude://cowork/...`)

| Deeplink | Query Parameters | Behavior |
|---|---|---|
| `claude://cowork/new` | `q`, `folder` (repeatable), `file` (repeatable), `source` | Opens `/task/new` to start a new Cowork task. |
| `claude://cowork/shared-artifact` | `uuid=<uuid>` *(required)* | Opens `/cowork-artifact?shared=<uuid>`. |

### C) CLI Session Import (`claude://resume`)

| Deeplink | Query Parameters | Behavior |
|---|---|---|
| `claude://resume?session=<uuid>` | `session=<uuid>` *(required)* | Imports a terminal Claude Code CLI session into Claude Desktop (`importCliSession`) and opens it. |

### D) Auth & Internal Hosts

| Deeplink | Notes |
|---|---|
| `claude://login/google-auth?code=...` | Google OAuth callback (only accepted if it matches an in-flight sign-in started by the app). |
| `claude://hotkey` | Focus/activation no-op handler. |
| `claude://sable-otter?k=...` | OS-level quick compose entry (`composeFromOs`). |
| `claude://preview` | Internal `nest` builds only (rejected in production builds). |
| `claude://debug-handoff` | Internal `nest` builds only (rejected in production builds). |

---

## 2. `claude://claude.ai/...` Routes

Dispatched under `host === "claude.ai"` by the first path segment:

### Direct SPA / Epitaxy (Code Tab) Navigation (`dispatchNavigate`)

| Deeplink | Behavior |
|---|---|
| `claude://claude.ai/epitaxy` | Code (Epitaxy) home screen. |
| `claude://claude.ai/epitaxy/sessions` | **Sessions (`Active` \| `Archived`)** list (`EpitaxySessionsRoute` — same target as sidebar *Group and sort → View all*). |
| `claude://claude.ai/epitaxy/search` | Code session search (`EpitaxySearchRoute`). |
| `claude://claude.ai/epitaxy/apps` | Epitaxy Apps (`EpitaxyAppsRoute`). |
| `claude://claude.ai/epitaxy/flask` | Epitaxy Flask (`EpitaxyFlaskRoute`). |
| `claude://claude.ai/epitaxy/mobile` | Epitaxy Mobile (`EpitaxyMobileRoute`). |
| `claude://claude.ai/epitaxy/artifact/<uuid>` | Epitaxy Artifact view (append `/chat` for artifact chat). |
| `claude://claude.ai/new` | New chat (`?surface=chat\|cowork&q=...&composer=...`). |
| `claude://claude.ai/chat/<uuid>` | Opens a specific conversation (`?browser=1` supported); invalid UUID falls back to `/recents`. |
| `claude://claude.ai/project/<uuid>` | Opens a specific project; invalid UUID falls back to `/projects`. |
| `claude://claude.ai/scheduled-task` *(or `/scheduled-task/<id>`)* | Opens scheduled tasks. |
| `claude://claude.ai/artifact/<id>` | Opens an artifact (`?org=<id>` optional). |
| `claude://claude.ai/customize/plugins/new` | Plugin install dialog (`?marketplace=...&plugin=...`). |

### Web / Deep-Link Fallback Routes

| Deeplink | Behavior |
|---|---|
| `claude://claude.ai/code/...` | Code project/session deep links. |
| `claude://claude.ai/claude-code-desktop` | Claude Code Desktop route. |
| `claude://claude.ai/cowork` *(and subpaths)* | Cowork view. |
| `claude://claude.ai/local_sessions/<id>` | Redirects to `/cowork/<id>`. |
| `claude://claude.ai/tasks` · `/task` | Tasks view. |
| `claude://claude.ai/space` | Space view. |
| `claude://claude.ai/settings` · `/admin-settings` | User and admin settings. |
| `claude://claude.ai/customize` | Customize view. |
| `claude://claude.ai/directory` | Directory view. |
| `claude://claude.ai/create` | Create view. |
| `claude://claude.ai/magic-link#<a:b>` | Magic-link sign-in (dropped on cold start). |
| `claude://claude.ai/sso-callback` | SSO sign-in callback. |
| `claude://claude.ai/mcp-auth-callback/<...>` | MCP server OAuth callback. |

---

## 3. Terminal Examples

```bash
open "claude://claude.ai/epitaxy/sessions"
open "claude://code/needs-input"
open "claude://code/continue?session=last"
open "claude://claude.ai/epitaxy/search"
open "claude://code/new?folder=/path/to/project"
```

> **Enterprise policy note:** When `disableDeepLinkRegistration` (`disableDeepLinks`) is enabled, only `login`, `magic-link`, and `sso-callback` are accepted; all other `claude://` links are dropped.
