# Codex / ChatGPT Desktop (macOS) — Deeplink Reference

## Inspected Build

| Field | Value |
|---|---|
| **App Path** | `/Applications/ChatGPT.app` *(Codex Desktop)* |
| **Version (`CFBundleShortVersionString` / `CFBundleVersion`)** | `26.1111.71025` (build `28661`) |
| **Bundled Codex CLI** | `0.169.0-alpha.11.1` (`Contents/Resources/codex-cli/CodexCLI.app`) |
| **Bundle ID** | `com.openai.codex` |
| **Registered URL Schemes (`CFBundleURLTypes`)** | `codex://`, `http://`, `https://` |
| **Inspected Date** | `2026-11-28` |
| **`Resources/app.asar` SHA-256** | `8e84a27e1cade4406a60854d2ae850e330d1de5c3dab5627b2a95c76fe685284` |
| **Main Process Handler** | `app.asar` → `.vite/build/early-bootstrap-631-9c86108a3befe979.js` (`app.on("open-url")` → `j()`, `J()`) & `.vite/build/early-bootstrap.js` |

---

## 1. Custom Scheme Deeplinks (`codex://...`)

Parsed in `early-bootstrap-631` by `j(url)`:

### A) Threads & Conversations

| Deeplink | Query Parameters | Route Kind |
|---|---|---|
| `codex://threads/new` *(or `codex://new`)* | `prompt`, `mode`, `path`, `projectId`, `originUrl`, `browserUrl`, `browserTabId`, `browserActive` | `newThread` — starts a new Codex thread. |
| `codex://threads/<thread_uuid>` | `hostId`, `prompt`, `browserUrl`, `browserTabId`, `browserActive`, `threadAccess=shared` | `localConversation` — opens a specific local thread. |
| `codex://threads/wake/<thread_uuid>` | *(none)* | `wakeQueuedThread` — wakes a queued thread. |
| `codex://shared-thread/<cx_32hex>` | `handoff_id=<uuid>` *(optional)* | `sharedCodexSnapshot` — opens a shared Codex snapshot. |
| `codex://chatgpt/share/<id>` *(or `/share/e/<id>`)* | *(none)* | `sharedChatGptConversation` — opens a shared ChatGPT conversation. |

### B) Settings (`codex://settings/...`)

| Deeplink | Query Parameters | Route Kind / Behavior |
|---|---|---|
| `codex://settings` | — | Opens Settings home (`settings`). |
| `codex://settings/<section>` | `#hash` *(optional)* | Opens a specific settings section (e.g. `codex://settings/connections`). |
| `codex://settings/connections/ssh` | `name` / `alias`, `projectPath`, `enabled=true\|false`, `activate=true\|false` | Opens/prefills SSH connection settings. |
| `codex://settings/connections/devices` | `pairingCode`, `projectPath`, `activate=true\|false` | Opens device pairing settings. |
| `codex://settings/personal-vault` | `type`, `name` | Opens `local-environments?view=personal-vault`. |
| `codex://settings/computer-use/<app>` | `google-chrome` maps to `chrome`, etc. | Opens Computer Use permissions for an app. |
| `codex://settings/plugins/...` · `codex://settings/mcp-app/...` | — | Opens Plugin / MCP App settings (`pluginMcpApp`). |

### C) Automations, Skills, Plugins, Code Review & Tools

| Deeplink | Query Parameters | Route Kind / Behavior |
|---|---|---|
| `codex://automations` | — | Opens Automations list (`automations`). |
| `codex://automations/<id>` | `automationSource=cloud\|local`, `edit=true\|false` | Opens or edits a specific automation (`automation`). |
| `codex://skills` | `category=<cat>` *(optional)* | Opens Skills catalog (`skills`). |
| `codex://plugins/<pluginId>` | `hostId` *(optional)* | Opens plugin details (`pluginDetail`). |
| `codex://plugins/<name>?marketplacePath=<path>` | `mode=share` *(optional)* | Opens local plugin detail or share dialog (`localPluginDetail`). |
| `codex://plugins/install/<name>?marketplace=<m>` | `marketplace` *(required)* | Starts marketplace plugin installation (`pluginInstall`). |
| `codex://plugins/<id>/app/...` · `codex://mcp-app/...` | `path=/...` | Opens Plugin MCP App (`pluginMcpApp`). |
| `codex://code-review?pullRequest=<https_url>` | `pullRequest` *(required, sole param)* | Opens PR code review (`codeReview`). |
| `codex://review?pr=<url>&path=<file>&line=<n>&side=left\|right` | `pr`, `path`, `line`, `side` | In-app Markdown PR diff link format. |
| `codex://cloud-environments/new` | *(none)* | Opens new cloud environment wizard (`cloudEnvironmentCreate`). |
| `codex://sites/<siteId>/edit` | `codex_thread_id`, `prompt`, `browser_url`, `account_id`, `hostId`, `site_edit_source=widget` | Opens site editor (`siteEdit`). |
| `codex://space/<path>` | *(none)* | Opens a Space page (`spacePage`). |
| `codex://browser?url=<http(s)_url>` | `url` *(required, sole param)* | Opens URL in the in-app browser (`browser`). |
| `codex://teams/<teamId>` · `codex://teams/<teamId>/join` | — | Opens team page (`team`) or join flow (`joinTeam`). |

### D) Other / Internal Destinations

| Deeplink | Query Parameters | Route Kind |
|---|---|---|
| `codex://launch` | — | `launch` |
| `codex://dots` | — | `dotsHome` |
| `codex://orbit` | — | `agentOnboarding` |
| `codex://health` | `tab`, `flow=onboarding` | `health` |
| `codex://presence/playground` | — | `presencePlayground` |
| `codex://activate/life_sciences` | — | `experienceActivation` |
| `codex://codex-app/apply-config` | — | `applyCodexAppConfig` |
| `codex://connector/oauth_callback` | `returnTo` | `connectorOAuthCallback` |
| `codex://pets/install` | `name`, `description`, `imageUrl` (`https`), `spriteVersionNumber` | `petInstall` |

---

## 2. Universal Links (`https://chatgpt.com/...`)

`j(url)` also intercepts specific `https://chatgpt.com` links and maps them into native routes:

- `https://chatgpt.com/codex/deeplink?target=team-join&team_id=<id>` → `joinTeam`
- `https://chatgpt.com/codex/deeplink?target=launch|dots|plugin&...` → `codex://launch`, `codex://dots`, `codex://plugins/...`, `codex://threads/<id|new>`
- `https://chatgpt.com/cloud-environments/new` → `cloudEnvironmentCreate`
- `https://chatgpt.com/plugins` and `/plugins/<id>` → `plugins` / `pluginDetail` (bypassed with `?no_universal_links`)
- `https://chatgpt.com/share/<id>` and `/share/e/<id>` → `sharedChatGptConversation`
- Space and library file URLs → `spacePage`, `libraryFile`

---

## 3. Terminal Examples

```bash
open "codex://threads/new"
open "codex://automations"
open "codex://skills"
open "codex://settings/connections"
open "codex://threads/<thread-uuid>"
```
