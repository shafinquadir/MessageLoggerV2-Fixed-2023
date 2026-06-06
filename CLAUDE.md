# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

MessageLoggerV2 is a **BetterDiscord plugin** that logs deleted messages, edit history, and ghost pings from Discord. It runs inside Discord's Electron process — there is no server, no build step, and no package manager. The plugin files are raw JavaScript deployed directly to BetterDiscord's plugins folder.

## Installation & Development

**No build step exists.** To "deploy" the plugin, copy both files to BetterDiscord's plugins folder:

- **Windows**: `%AppData%\BetterDiscord\plugins\`
- **macOS**: `~/Library/Application Support/BetterDiscord/plugins/`
- **Linux**: `~/.config/BetterDiscord/plugins/`

Enable both plugins in BetterDiscord Settings → Plugins. ZeresPluginLibrary will be auto-downloaded on first launch if missing.

There are no lint, test, or build commands. Iterate by editing the `.plugin.js` files and reloading the plugin in BetterDiscord (via the reload button in the plugins panel, or Ctrl+R in Discord).

## Repository Layout

```
MessageLoggerV2/
  MessageLoggerV2.plugin.js   # Main plugin (~5620 lines) — edit this
  1XenoLib.plugin.js          # Bundled XenoLib dependency (~2735 lines)
readme.md
```

## Architecture

### Runtime Environment

The plugin runs inside Discord (Electron + Node.js). It has access to:
- **`BdApi`** — BetterDiscord's global API (settings, patching, webpack access)
- **`require()`** — Node.js built-ins (`fs`, `path`, `http`, `electron`, `request`, `mime-types`, `url`)
- **React** — Discord's UI framework; available via webpack module introspection
- **Discord's Flux dispatcher** — event bus for all Discord client-side events

### Plugin Lifecycle

```
load()                  # Empty; called when BD loads the plugin file
start()                 # Checks for ZeresPluginLibrary / XenoLib; downloads if missing
  └─ initialize()       # Core setup: patches, event listeners, image cache server, data load
stop() / shutdown()     # Removes all patches, closes server, saves data
```

### Main Class

`MessageLoggerV2` (ES5-style prototype class) defined in `MessageLoggerV2.plugin.js`. The entire plugin lives in this one class with ~74 methods.

### In-Memory Data Model

Four maps hold all logged message data, persisted to disk via `BdApi.getData` / `BdApi.setData`:

| Map | Purpose |
|-----|---------|
| `this.messageRecord` | All messages seen (keyed by message ID) |
| `this.deletedMessageRecord` | Deleted message IDs → channel ID |
| `this.editedMessageRecord` | Edited message IDs → channel ID |
| `this.purgedMessageRecord` | Bulk-deleted message IDs → channel ID |

Settings are also stored via `BdApi.getData('MessageLoggerV2', 'settings')`.

### Data Flow

1. Discord fires a dispatcher event (`MESSAGE_DELETE`, `MESSAGE_UPDATE`, etc.)
2. `onDispatchEvent()` intercepts it, applies whitelist/blacklist/ignore rules
3. Message data is stored in the in-memory maps and queued for `efficientlySaveData()`
4. User opens the logs modal → `openWindow()` → `buildMenu()` renders the tabbed UI
5. React patches via `patchMessages()` tint deleted messages and show edit history inline
6. Cached images are served locally by an `http.Server` on port **7474**

### Key Sections by Line Range

| Feature area | Approximate lines |
|---|---|
| Settings UI (`buildSetting`, `getSettingsPanel`) | 1175–1735 |
| Data persistence (`saveData`, `saveBackup`, `handleDataSaving`) | 1738–1832 |
| Image caching (`cacheImage`, `ImageCacheServer`) | 2526–2568 |
| Message patching / React hooks (`patchMessages`) | 3170–3461 |
| UI / modal rendering (`openWindow`, `buildMenu`) | 3461–4488 |
| Message filtering (`getFilteredMessages`, `refilterMessages`) | 4123–4241 |
| Context menus | 4488–5620 |

## BetterDiscord API Conventions

- **Webpack module access**: `BdApi.findModule(filter)` or `BdApi.findAllModules(filter)` — used to grab Discord's internal React components, stores, and utilities at runtime.
- **React patching**: `BdApi.monkeyPatch(module, 'method', { before/after/instead })` — wraps Discord's own component render functions to inject deleted/edited indicators.
- **Settings storage**: `BdApi.getData(pluginName, key)` / `BdApi.setData(pluginName, key, value)` — JSON-serialized; plugin ID is `'MessageLoggerV2'`.
- **Notifications**: Delegated to XenoLib (`XenoLib.showToast`, `XenoLib.showNotification`).
- **Context menus**: Patched via `BdApi.monkeyPatch` on Discord's `ContextMenu` components.

## Dependency Model

| Dependency | Source | Role |
|---|---|---|
| **ZeresPluginLibrary** | Auto-downloaded on first run | Webpack utilities, React tools, UI components, plugin boilerplate |
| **XenoLib** (`1XenoLib.plugin.js`) | Bundled in repo | Notifications, color pickers, file pickers, shared UI utilities |
| Node.js built-ins | Electron | `fs` (file I/O), `http` (image cache server), `path`, `electron` (shell), `request` (HTTP), `mime-types`, `url` |

When editing `1XenoLib.plugin.js`, be aware it is also a standalone library used by other plugins — changes here affect only this local copy.

## Important Constraints

- **Discord updates break the plugin** — Discord's internal webpack module names and component structures change without notice. When patching stops working, re-identify the target module via `BdApi.findModule`.
- **No TypeScript, no transpilation** — keep code in ES5/ES6 compatible with Electron's Chromium version bundled with Discord.
- **Single-file monolith** — all plugin logic stays in `MessageLoggerV2.plugin.js`; do not split into multiple files.
- **Plugin metadata header** — the `@name`, `@version`, `@description`, `@author`, and `@website` JSDoc block at the top of the file is parsed by BetterDiscord; keep it intact and update `@version` on any release.
