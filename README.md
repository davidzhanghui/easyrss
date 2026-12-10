<div align="center">
  <img src="docs/assets/app-icon.svg" width="112" height="112" alt="EasyRSS App Icon" />
  <h1>EasyRSS · 轻订</h1>
  <p><strong>A frontend-only, local-first editorial RSS reader crafted with React 18, TypeScript, Tailwind CSS v4 &amp; IndexedDB.</strong></p>

  <p>
    <a href="README.md"><strong>English</strong></a> &nbsp;·&nbsp;
    <a href="README_ZH.md">简体中文</a> &nbsp;·&nbsp;
    <a href="https://davidzhanghui.github.io/easyrss/">Landing Page (with 42s Promo Film)</a> &nbsp;·&nbsp;
    <a href="https://easy-rss.zkf15138.workers.dev">Live Demo</a>
  </p>

  <p>
    <a href="../../actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/davidzhanghui/easyrss/ci.yml?branch=main&style=flat-square&label=CI" alt="CI" /></a>
    <img src="https://img.shields.io/badge/Stack-React%2018%20%7C%20TypeScript%205.6%20%7C%20Vite%206-1978F0?style=flat-square" alt="React 18 + TypeScript 5.6 + Vite 6" />
    <img src="https://img.shields.io/badge/Storage-IndexedDB%20(Dexie%204)-2EA866?style=flat-square" alt="IndexedDB (Dexie 4)" />
    <img src="https://img.shields.io/badge/Themes-10%20Editorial%20Palettes-CC785C?style=flat-square" alt="10 Editorial Palettes" />
    <img src="https://img.shields.io/badge/Tests-72%20Unit%20Tests-1978F0?style=flat-square" alt="72 Unit Tests" />
    <img src="https://img.shields.io/badge/License-MIT-555555?style=flat-square" alt="MIT License" />
  </p>
</div>

---

## Why EasyRSS?

Most feed readers lock your subscriptions behind accounts, servers, or algorithmic timelines. **EasyRSS (轻订)** gives you a quiet, distraction-free letterpress desk that runs entirely inside your browser — no backend, no account, no telemetry:

- **100% Local-First**: Feeds, folders, articles, and read/star/read-later state live in your browser's `IndexedDB` + `localStorage`. Open the app, read cached articles, and search offline.
- **Pure Frontend Static Host**: Zero server runtime required for the core reader; deploy anywhere static files are served (Cloudflare Workers Assets, GitHub Pages, Vercel, or localhost).
- **Pluggable `FetchProxy` & Zero-Leakage Builds**: Fetching is abstracted as a swappable `FetchProxy` strategy layer with a 5-minute circuit breaker, paired with an optional zero-dependency SSRF-hardened Node proxy (`server/rss-proxy/`).

---

## Screenshots & 42s Promo Film

<div align="center">
  <table>
    <tr>
      <td align="center" width="50%">
        <img src="docs/screenshots/light.png" width="440" alt="EasyRSS Light Mode (Moss)" /><br />
        <sub><strong>Three-Pane Letterpress Workspace (Moss)</strong> — Collapsible folders, live unread counts &amp; serif reading paper</sub>
      </td>
      <td align="center" width="50%">
        <img src="docs/screenshots/dark.png" width="440" alt="EasyRSS Dark Mode (Midnight)" /><br />
        <sub><strong>Night Reading Room (Midnight)</strong> — Warm charcoal palette with zero-flash pre-paint theme resolution</sub>
      </td>
    </tr>
  </table>
</div>

> **42s Product Film & Interactive Sandbox**: Visit the [Landing Page](https://davidzhanghui.github.io/easyrss/) (or open [`docs/index.html`](docs/index.html) locally) to watch the 1080p promo video ([`docs/assets/easyrss-promo.mp4`](docs/assets/easyrss-promo.mp4)) and interactively preview all 10 editorial eye-care themes, font sizes, and line heights.

---

## Features

### 1. Three-Pane Letterpress Workspace & Mobile Reader
- **Draggable Split Panes**: Sidebar ↔ Article List ↔ `.letter` Reading Card with draggable dividers (`PaneResizer`, double-click to reset) and persisted widths.
- **Smart Views & Batch Actions**: All Articles / Unread / Starred / Read Later with live unread badges, newest/oldest sort, infinite scroll (40 articles/page), and bulk mark-read / mark-unread / star / delete.
- **Hardened Editorial Reader**: `DOMPurify` HTML sanitization, `http(s)`-only link filtering, `no-referrer` lazy images, self-hosted `@fontsource` serif typography (`EB Garamond`, `Cormorant Garamond`, `Crimson Pro`, `Spectral`, `Lora`, `Literata`, `Noto Serif SC`), and quick star / read-later / copy-link / Web Share / open-original actions.
- **Responsive Mobile Layout**: Slide-over navigation drawer, bottom tab bar, full-screen `/article/:articleId` reader route, and touch-safe action visibility.

### 2. 10 Curated Editorial Themes (`7 Light + 3 Dark`)
- **7 Light Palettes**: Moss (`#f3f1e9`), Claret (`#f4efe7`), Indigo (`#f0f2f1`), Umber (`#f6f0e3`), Mulberry (`#f3eff1`), Graphite (`#f2f2ef`), Teal (`#edf2f1`).
- **3 Dark Palettes**: Midnight (`#23211c`), Dusk (`#1b1f2a`), Forest (`#1c211d`).
- **Independent Auto Slots & Zero-Flash Boot**: `Follow system` mode supports separate `When light` and `When dark` theme slots, resolved synchronously before first paint in `index.html`.

### 3. Subscriptions, OPML & Auto-Refresh
- **RSS / Atom Normalization**: Parses RSS 2.0, RSS 1.0 (RDF), and Atom into a unified schema with deterministic article IDs (`guid > link > hash(feedId+title+url)`).
- **Folders & OPML Migration**: Add, rename, delete, move feeds across folders (with collapse/expand all), and import/export standard OPML 2.0 files (`docs/recommended-feeds.opml` included).
- **Smart Refresh & Demo Seed**: Single-feed or 3-worker `refreshAll`, configurable auto-refresh (`manual` / `15m`–`24h`) gated by `visibilitychange` and `online` events, plus first-run demo data with one-click cleanup.

### 4. Keyboard-First Navigation & `⌘K` Command Palette
- **Command Palette (`⌘K` / `Ctrl K`)**: Jump across views, toggle light/dark, refresh feeds, or search articles instantly.
- **Single-Key Shortcuts**: `j` / `k` (next/prev article), `o` (open), `s` (star/unstar), `m` / `u` (mark read/unread), `r` (refresh), `/` (focus search), `?` (shortcuts help).

### 5. Offline PWA & Self-Hosted Fonts
- **App Shell Caching**: `manifest.json` + Service Worker (`public/sw.js`) caches the app shell under build-versioned cache keys (`easy-rss-<buildId>`), keeping cached history readable offline.
- **Zero Font-CDN Requests**: All Latin & CJK fonts are bundled locally via `@fontsource` (`src/fonts.ts`), avoiding external Google Fonts requests.

---

## Architecture

```mermaid
flowchart TB
    subgraph UI["Presentation Layer (React 18 + Tailwind v4)"]
        Top["TopBar · ThemeSwitcher<br/>⌘K CommandPalette · AddFeedModal"]
        Side["Sidebar<br/>Smart Views · Folders · OPML"]
        List["ArticleList · ArticleCard<br/>Infinite Scroll · Batch Ops"]
        Read["Reader (.letter Card)<br/>DOMPurify · Serif Typography"]
    end

    subgraph State["Client State & Query Layer"]
        RQ["TanStack Query 5<br/>40/page Infinite Cursor · Granular Invalidation"]
        ZS["Zustand 5<br/>Persisted Settings (10 Themes) · UI & Toasts"]
    end

    subgraph Services["RSS & Proxy Services"]
        FS["FeedService & ArticleService<br/>3-Worker Refresh · Dedup"]
        FP["FetchProxy Strategy Layer<br/>Direct (5s) → Custom Proxy (10s) · 5m Breaker"]
        Parse["FeedParser & OPMLService<br/>RSS 2.0 / RDF / Atom · OPML 2.0"]
    end

    subgraph Local["Browser Persistence"]
        IDB[("IndexedDB (Dexie 4 · v5)<br/>Compound Indexes · 0/1 Flags")]
        LS[("localStorage<br/>easy-rss-settings")]
    end

    subgraph Proxy["Optional Self-Hosted Proxy (server/rss-proxy)"]
        Node["Zero-Dependency Node Server<br/>Token Auth · SSRF IP Pinning · /healthz"]
    end

    Top & Side & List & Read --> RQ & ZS
    RQ --> IDB
    ZS --> LS
    Side & List & Top --> FS & Parse
    FS --> FP & Parse & IDB
    FP -. "CORS fallback (SSH tunnel / TLS)" .-> Node
```

### Data Layer Design Highlights
- **Index-Windowed Cursor Pagination**: Queries on `db.articles` ride compound indexes (`[feedId+publishedAt]`, `[isRead+publishedAt]`, `[isStarred+publishedAt]`, `[isReadLater+publishedAt]`, `publishedAt`, and `[feedId+isRead]`), keeping out-of-page rows out of memory.
- **0/1 Wire Normalization**: IndexedDB cannot index raw booleans; `toWire()` / `fromWire()` normalize `isRead`, `isStarred`, and `isReadLater` to `0/1` at the repository boundary (`schema v4` + `v5`).
- **Non-Destructive Upserts**: Re-fetching a feed never overwrites existing read, starred, or read-later user flags.

---

## Project Structure

```text
easyrss/
├── src/
│   ├── components/             # Layout, TopBar, Sidebar, ArticleList, ArticleCard, Reader,
│   │                           # ThemeSwitcher, PaneResizer, Modal, dialogs, AddFeedModal,
│   │                           # CommandPalette, ShortcutsModal, Toasts, EmptyState, SettingsPage
│   ├── pages/                  # HomePage (3-pane desktop) & ArticlePage (mobile fullscreen)
│   ├── services/rss/           # fetcher (FetchProxy), parser, feedService, articleService,
│   │                           # searchService, opmlService, demoSeed
│   ├── db/database.ts          # Dexie 4 v5 schema, compound indexes & repositories
│   ├── stores/appStore.ts      # Zustand persisted settings, UI state & toast queue
│   ├── hooks/                  # useData (TanStack Query), useAutoRefresh, useKeyboardShortcuts, useT
│   ├── utils/                  # sanitize (DOMPurify), helpers (stripHtml, safeHttpUrl), build
│   ├── themes.ts               # 10-theme registry (7 light + 3 dark + auto migration)
│   ├── i18n.ts                 # Bilingual zh / en dictionary
│   ├── fonts.ts                # Self-hosted @fontsource font imports
│   └── index.css               # Tailwind v4 @theme semantic tokens + component layer
├── server/rss-proxy/           # Optional zero-dependency Node CORS proxy (server.mjs, ssrf.mjs, deploy.sh)
├── public/                     # PWA manifest.json, sw.js, favicon.svg, icons
├── docs/                       # Bilingual landing page (docs/index.html), screenshots, 42s promo & covers
├── rss.sh                      # Optional local dev server + SSH tunnel helper script
├── wrangler.jsonc              # Cloudflare Workers static assets config (./dist via build:public)
├── SECURITY.md                 # Vulnerability reporting & SSRF hardening guide
├── CONTRIBUTING.md             # Development & code conventions
└── package.json                # Scripts, dependencies & Vitest config
```

---

## Quick Start & Configuration

### Prerequisites
- **Node.js 18+** (Node 20+ recommended)

### Local Development
```bash
git clone https://github.com/davidzhanghui/easyrss.git
cd easyrss
npm install
npm run dev       # Start Vite dev server at http://localhost:3100
npm run check     # Run tsc + eslint + prettier check + vitest + vite build
```

> **Note on the Live Demo**: The hosted [Live Demo](https://easy-rss.zkf15138.workers.dev) is a pure static deployment **without a fetch proxy**, so feeds that block cross-origin requests cannot be refreshed there (seeded demo articles work normally). To fetch arbitrary feeds, run locally with a self-hosted proxy below.

### Optional: Self-Hosted CORS Proxy (`server/rss-proxy/`)
Copy `.env.example` to `.env` and restart `npm run dev` after changes:
```bash
VITE_RSS_PROXY=auto      # auto | direct | custom | allorigins | corslol | codetabs
VITE_RSS_PROXY_URL=https://your-proxy.example.com/?token=<TOKEN>&url={url}
```

Deploy the included zero-dependency Node proxy on a VPS (listens on `127.0.0.1` only):
```bash
cd server/rss-proxy
./deploy.sh root@<your-vps>    # Installs Node, creates user, registers systemd & checks /healthz
```
Open an SSH tunnel (`ssh -L 18766:127.0.0.1:8765 <host>`) or use `./rss.sh start` (configure `RSS_TUNNEL_HOST` in `.env`) and set `VITE_RSS_PROXY=custom` in `.env`.

**Security & Hardening** (see [SECURITY.md](SECURITY.md)):
- Constant-time token verification (`x-proxy-token`, `Authorization: Bearer`, or `?token=`).
- SSRF defense: every resolved DNS address must be public, sockets pin to the vetted IP (preventing DNS rebinding), and redirects are re-validated hop-by-hop.
- Set `RSS_PROXY_ALLOW_ORIGIN` to your front-end origin in production and scrub `?token=` query logs if behind nginx.

### Deploying as a Static Site
```bash
npx wrangler deploy      # Triggers build:public via wrangler.jsonc
# Or for other static hosts:
npm run build:public     # Strips VITE_RSS_PROXY_URL so local tokens never leak into dist/
```

> ⚠️ Never deploy `npm run build` output if your local `.env` contains a secret proxy token in `VITE_RSS_PROXY_URL`. Always use `npm run build:public` and verify `grep -r "<your-token>" dist` returns empty.

---

## Running Tests

EasyRSS includes **72** unit tests across 5 test suites covering RSS/Atom parsing, OPML import/export, HTML sanitization & URL safety, `FetchProxy` circuit-breaker fallback logic, and SSRF IPv4/IPv6 blocking:

```bash
npm test          # Run Vitest suite once
npm run check     # Full gate: lint + format:check + test + build
```

---

## Privacy, Known Limitations & Roadmap

- **Privacy**: Zero backend, accounts, or analytics. HTML is sanitized via DOMPurify, links accept `http(s)` only, images send `no-referrer`, and fonts are bundled locally. Only the initial demo articles reference sample photos (cleared permanently via *Clear demo data*).
- **Known Limitations**: Cross-origin feeds require a proxy; no built-in cross-device sync (use OPML export/import to migrate feeds); search uses substring matching on `title`/`snippet`/`author`.
- **Roadmap**: Virtualized lists (`@tanstack/virtual`), full-text search (MiniSearch / Orama), Cloudflare Worker proxy + optional sync, reading progress & full-content extraction.

---

## Easy Family · 「轻」系列开源项目

| Project | Chinese | Platform / Stack | Description | Repository | Landing Page |
| --- | --- | --- | --- | --- | --- |
| **EasyLib** | 轻阅 | iOS 17+ · SwiftUI / SwiftData | Local-first e-book reader & multimodal AI study companion | [davidzhanghui/easylib](https://github.com/davidzhanghui/easylib) | [easylib](https://davidzhanghui.github.io/easylib/) |
| **EasyGame** | 轻游 | Desktop / Web · Mini-Game Hub | Lightweight offline-ready desktop mini-game collection | [davidzhanghui/easygame](https://github.com/davidzhanghui/easygame) | [easygame](https://davidzhanghui.github.io/easygame/) |
| **EasyRSS** | 轻订 | Web / PWA · React 18 / IndexedDB | Local-first editorial RSS reader with 10 themes & self-hosted proxy | [davidzhanghui/easyrss](https://github.com/davidzhanghui/easyrss) | [easyrss](https://davidzhanghui.github.io/easyrss/) |
| **EasyMail** | 轻邮 | Web / Desktop · Mail Workspace | Clean, local-first mail archive and letterpress reading client | [davidzhanghui/easymail](https://github.com/davidzhanghui/easymail) | [easymail](https://davidzhanghui.github.io/easymail/) |
| **EasyBar** | 轻吧 | macOS · Menu Bar Utility | Lightweight native macOS menu bar companion | [davidzhanghui/easybar](https://github.com/davidzhanghui/easybar) | [easybar](https://davidzhanghui.github.io/easybar/) |
| **EasyLark** | 轻雀 | Web / Desktop · Workspace Tool | Streamlined productivity and lightweight collaboration tool | [davidzhanghui/easylark](https://github.com/davidzhanghui/easylark) | [easylark](https://davidzhanghui.github.io/easylark/) |

---

## Contributing & License

Issues and Pull Requests are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) and run `npm run check` before submitting.

Released under the [MIT License](LICENSE) © 2026.
