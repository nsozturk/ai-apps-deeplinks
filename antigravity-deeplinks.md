# Antigravity & Antigravity IDE (macOS) — Deeplink Reference

## Inspected Builds

### 1. Antigravity App (`/Applications/Antigravity.app`)

| Field | Value |
|---|---|
| **App Path** | `/Applications/Antigravity.app` |
| **Version (`CFBundleShortVersionString` / `CFBundleVersion`)** | `2.36.0` |
| **Bundle ID** | `com.google.antigravity` |
| **Registered URL Scheme (`CFBundleURLTypes`)** | `antigravity://` (`CFBundleTypeRole: Editor`) |
| **Internal Privileged Schemes (`dist/customScheme.js`)** | `plugin://`, `agy-favicon://`, `agy-browser-stream://` |
| **Inspected Date** | `2026-11-28` |
| **`Resources/app.asar` SHA-256** | `d2bc25eab00f2ff6f14395e45f13347eef605af5a63f28db7edbfd2ab42a7571` |
| **Main Process Handler** | `app.asar` → `dist/main.js` (`app.on('open-url')` → `handleDeepLink()`), `dist/preload.js` (`window.deepLink`), `dist/remote/signInReturn.js` |

### 2. Antigravity IDE (`/Applications/Antigravity IDE.app`)

| Field | Value |
|---|---|
| **App Path** | `/Applications/Antigravity IDE.app` |
| **Version (`CFBundleShortVersionString` / `CFBundleVersion`)** | `2.8.0` |
| **Bundle ID** | `com.google.antigravity-ide` |
| **Registered URL Scheme (`CFBundleURLTypes`)** | `antigravity-ide://` (`product.json` → `urlProtocol: "antigravity-ide"`) |

---

## 1. Antigravity App (`antigravity://`) Architecture

Electron's `dist/main.js` handles incoming `open-url` events in `handleDeepLink(url)`:

1. **SSH Sign-In Return (`remoteManager.takeSignInReturn(url)`):**
   - After browser authentication, `https://antigravity.google/auth-success?app=antigravity` redirects to **`antigravity://oauth-success`**.
   - If the sign-in was initiated from an SSH window, that SSH window is raised instead of a local window, while the local Hub receives the URL quietly (`sendDeepLinkQuietly`) so its plugin list refreshes.
2. **OAuth Flag Refresh (`isOAuthSuccessLink`):**
   - Matches `url.protocol === "antigravity:"` and `url.hostname === "oauth-success"`, triggering `mendelFlagSync.refresh()`.
3. **Local Hub Forwarding (`IPC: 'deep-link'`):**
   - Deep links are intentionally never routed to SSH windows (they may carry auth codes).
   - If a local Hub window is ready, `hubContents.send('deep-link', url)` delivers it immediately; while bootstrapping, it is queued in `pendingDeepLink` and read via `window.deepLink.getStoredDeepLink()` (`ipcMain: 'deep-link:get-stored'`).

### Known `antigravity://` Deeplinks

| Deeplink | Source | Behavior |
|---|---|---|
| `antigravity://oauth-success` | `dist/remote/signInReturn.js`, `dist/main.js` | OAuth completion callback: refreshes feature flags, raises the target local or SSH window, and dispatches `deep-link` to the renderer. |
| `antigravity://<other>` | `dist/main.js` → `dist/preload.js` (`window.deepLink.onDeepLink`) | Forwarded verbatim to the Hub renderer served by `Contents/Resources/bin/language_server`. *(No other hardcoded `antigravity://` paths exist in `app.asar`'s main process.)* |

### Internal Electron Schemes (`dist/customScheme.js` — not external deeplinks)

| Scheme | Purpose |
|---|---|
| `plugin://<authority>` | Maps local plugin servers (`http://localhost:<port>`) onto a privileged `plugin://` origin. |
| `agy-favicon://<token>/` | Serves cached favicon bytes to Hub `<img>` tags without network access. |
| `agy-browser-stream://` | Serves the isolated browser capture page in its own Electron partition. |

---

## 2. Antigravity IDE (`antigravity-ide://`)

Built on VS Code (`urlProtocol: "antigravity-ide"`), supporting standard VS Code URI routes:

| Deeplink | Behavior |
|---|---|
| `antigravity-ide://file/<absolute-path>` | Opens a file or workspace folder (supports `:line:column`). |
| `antigravity-ide://settings/<setting-key>` | Opens Settings focused on a specific key. |
| `antigravity-ide://<publisher>.<extension>/<path>` | Dispatches to an installed extension's registered URI handler. |

---

## 3. Terminal Examples

```bash
open "antigravity://oauth-success"
open "antigravity-ide://file/path/to/project"
```
