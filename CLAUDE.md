# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Delta Widgets — a desktop widget maker built with **Tauri v2 + React 18 + TypeScript (Vite)**. Rust backend, React frontend. Primarily targets **Windows** (Windows media-control and icon APIs are used directly); some macOS support exists. Users build desktop widgets three ways: a drag-and-drop visual editor (`json`), a custom HTML folder (`html`), or an embedded webpage (`url`).

## Commands

```bash
npm run tauri dev      # Full app: Rust + Vite HMR (port 1420). Primary dev loop.
npm run tauri build    # Production bundle (installers, updater artifacts).
npm run dev            # Frontend only (Vite). Rust not compiled.
npm run build          # Frontend typecheck + build: runs `tsc && vite build`.
npm run create:migration <name>   # Scaffold a manifest migration (see below).
npm run bump           # npm version patch + sync tauri.conf.json & Cargo.toml.
```

- **Typecheck = `npm run build`** (`tsc` runs first). There is no separate lint step and **no test framework is configured** — despite CONTRIBUTING mentioning tests, `package.json` has no test runner and there are no test files.
- Update-distribution helpers: `npm run gen:latest`, `serve:update`, `test:update` (build + generate `latest.json` + serve on :3000 to test the auto-updater locally).
- Rust profile is size-optimized with `panic = 'abort'` and LTO; release builds are slow.

## Multi-window / multi-entry architecture (most important)

Vite has **four HTML entry points** (`vite.config.ts` `rollupOptions.input`), each a fully independent React app with its own `main.tsx`, theme store, and Zustand stores:

| Entry HTML | Source dir | Tauri window label | Purpose |
|---|---|---|---|
| `index.html` | `src/main` | `main` | Library/management window, settings, add-widget. Closing **hides** it (app lives in tray). |
| `creator-index.html` | `src/creator` | `creator` | Visual drag-and-drop editor. |
| `widget-index.html` | `src/widget` | `widget-<key>` / `widget-preview-<key>` | Runtime that renders a `json` widget. |
| `ai-index.html` | `src/ai` | assistant | Optional AI assistant chat. |

Windows are created from Rust in `src-tauri/src/commands/widget.rs`. Cross-window data is passed via **injected init scripts**, not props/routing:
- Creator receives `window.__INITIAL_STATE__` = `{ manifestPath, wallpaper, existingKeys }`.
- JSON widget receives `window.__INITIAL_WIDGET_STATE__` = `{ manifestPath }`.

`html` widgets don't load a Vite bundle — they're served from a **local HTTP server** (`src-tauri/src/plugins/localhost.rs`, port from `get_custom_server_port()`) at `http://localhost:<port>/<key>/index.html`. `url` widgets load the remote page directly and keep a draggable titlebar unless pinned.

UI component library is **Microsoft Fluent UI** (`@fluentui/react-components`). State is **Zustand** throughout.

## The manifest is the source of truth

A widget is a folder under `$APPDATA/widgets/<key>/` containing `manifest.json`, typed as `IWidget` in `src/types/manifest.ts`. `elements` is a **recursive tree** of `IWidgetElement` (`children[]`). `widgetType` is `json | html | url`. On startup, `init.rs::init_widgets` spawns a window for every widget with `visible: true`. Publishing (`widget.rs::publish_widget`) sets `published`/`publishedAt` and copies the manifest into the widgets dir; unpublished widgets are Drafts.

### Creator state: `src/creator/stores/useManifestStore.ts`

Central store holding the manifest under edit. Key patterns to preserve when editing:
- **`elementMap`** — a flat `id → { path, parentPath, index, parentId }` map derived from the recursive tree by a store subscription. `path` is a lodash path (e.g. `[0].children[1]`); all element mutations use `lodash.get/set` against `` `elements${path}` ``.
- **Auto-save** — a subscription debounces (500ms) writing `manifest.json` to disk and regenerating the thumbnail. Do not add ad-hoc disk writes.
- **Undo/redo** — a separate 700ms leading-edge debounced history subscription, 50-entry stack, guarded by `isUndoRedo`.

### Widget runtime variables: `src/widget`

JSON widgets support handlebar-like variables: `{{time:HH:mm}}`, `{{media:title}}`, `{{system:cpu_usage}}`, `{{weather:city}}`, `{{custom:key}}`. `useVariableStore` holds raw data; `useVariableUpdater` maps it into per-namespace formatter functions stored in `useDynamicTextStore` (keys: `time/date/datetime/media/system/weather/custom`); text resolves `{{namespace:arg}}` by invoking these. **Variables only work in `json` widgets** — HTML/URL widgets must call Tauri commands themselves.

## Rust ↔ TS bridge

All `invoke` calls are centralized and typed in **`src/common/commands.ts`** (`commands` object) — do not scatter raw `invoke()` calls. Rust commands live in `src-tauri/src/commands/*.rs` (media, audio, chat, system, services, widget, store, analytics, migrate), registered in `src-tauri/src/lib.rs`'s `invoke_handler!`. **Adding a command = three edits**: implement in a `commands/*.rs` module → register in `lib.rs` → add a typed wrapper in `common/commands.ts`.

App bootstrap is `lib.rs::run` → `setup::init::init_app` (updater, tray, autostart, widgets, DB). The `main` window's close is intercepted in `lib.rs` to hide instead of quit.

## Two separate migration systems (do not confuse them)

1. **Manifest migrations** — `src-tauri/src/migrations/*.rs` implementing the `Migration` trait (`src-tauri/src/migration.rs`). These transform every installed widget's `manifest.json` (JSON edits) or seed/remove template widgets. Run on startup (`Direction::Up`), tracked in `$APPDATA/.migrations.json`. **Create with `npm run create:migration <name>`** — it scaffolds the `.rs` file *and* rebuilds `migrations/mod.rs::all_migrations()` in chronological order. The generated `up()` **panics** until you implement it.
2. **SQLite migrations** — `src-tauri/migrations/*.sql` (sqlx), for the local DB (`chats`, `messages`, `media_history`) backing the AI assistant and media history. Run via `db.rs`.

Bundled widget templates live in `src-tauri/widget_templates/` (embedded into the binary via `include_dir!` as `TEMPLATES`) and are copied to `$APPDATA/widgets/` on first run.

## AI assistant (`src/ai`)

Optional, **BYOK** (bring-your-own-key): OpenAI / Anthropic / Google / Ollama / OpenRouter via the Vercel **AI SDK** (`ai`, `@ai-sdk/*`). `src/ai/lib/customChatTransport.ts` implements a `ChatTransport` with **no HTTP backend** — it runs `streamText` client-side, persists messages to SQLite through Tauri commands, auto-generates chat titles, and exposes widget-generation + media-history tools (`src/ai/tools/widget_tools.ts`). API keys are stored encrypted via `tauri-plugin-keyring`. Everything AI is gated so core widget functionality works without it.

## Versioning & release

`Cargo.toml`, `tauri.conf.json`, and `package.json` versions must stay in sync — `npm run bump` handles this. Releases run through GitHub Actions (`.github/workflows/release.yml`, `post-release.yml`); the auto-updater pulls `latest.json` from GitHub Releases (`tauri.conf.json` `plugins.updater`). Docs are MkDocs (`docs/`, `mkdocs.yml`) published via `docs.yml`.
