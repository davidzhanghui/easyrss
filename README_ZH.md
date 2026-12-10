<div align="center">
  <img src="docs/assets/app-icon.svg" width="112" height="112" alt="轻订 EasyRSS 图标" />
  <h1>轻订 · EasyRSS</h1>
  <p><strong>纯前端、本地优先的信笺风开源 RSS 阅读器（React 18 + TypeScript + Tailwind CSS v4 + IndexedDB）</strong></p>

  <p>
    <a href="README.md">English</a> &nbsp;·&nbsp;
    <a href="README_ZH.md"><strong>简体中文</strong></a> &nbsp;·&nbsp;
    <a href="https://davidzhanghui.github.io/easyrss/">项目落地页（含 42 秒宣传片）</a> &nbsp;·&nbsp;
    <a href="https://easy-rss.zkf15138.workers.dev">在线 Demo</a>
  </p>

  <p>
    <a href="../../actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/davidzhanghui/easyrss/ci.yml?branch=main&style=flat-square&label=CI" alt="CI" /></a>
    <img src="https://img.shields.io/badge/技术栈-React%2018%20%7C%20TypeScript%205.6%20%7C%20Vite%206-1978F0?style=flat-square" alt="React 18 + TypeScript 5.6 + Vite 6" />
    <img src="https://img.shields.io/badge/存储-IndexedDB%20(Dexie%204)-2EA866?style=flat-square" alt="IndexedDB (Dexie 4)" />
    <img src="https://img.shields.io/badge/主题-10%20套编辑风色板-CC785C?style=flat-square" alt="10 套编辑风色板" />
    <img src="https://img.shields.io/badge/测试-72%20项单元测试-1978F0?style=flat-square" alt="72 项单元测试" />
    <img src="https://img.shields.io/badge/License-MIT-555555?style=flat-square" alt="MIT License" />
  </p>
</div>

---

## 为什么做「轻订」？

市面上许多阅读服务将你的订阅列表与阅读状态锁在云端账号、广告或算法推荐流里。**轻订（EasyRSS）** 回归阅读本身——在浏览器里还原一张安静、耐读、完全属于自己的信笺桌面，**没有后端、没有账号、没有遥测**：

- **100% 本地优先（Local-First）**：所有订阅源、文件夹、文章正文与已读/收藏/稍后阅读状态均保存在浏览器 `IndexedDB` 与 `localStorage` 中，断网也能正常打开、翻阅历史并搜索本地文章。
- **纯前端静态托管**：核心应用无需任何服务端数据库或后端进程，构建后即可运行于任意静态托管平台（Cloudflare Workers Assets、GitHub Pages、Vercel 或本地静态服务）。
- **抓取通道可插拔与构建零泄密**：将远程抓取抽象为可替换的 `FetchProxy` 策略层（自带 5 分钟熔断器），同时提供零第三方依赖、带 SSRF 公网 IP 固定防护的 Node 透传代理（`server/rss-proxy/`）。

---

## 界面预览与 42 秒宣传片

<div align="center">
  <table>
    <tr>
      <td align="center" width="50%">
        <img src="docs/screenshots/light.png" width="440" alt="轻订三栏浅色界面（墨绿 Moss）" /><br />
        <sub><strong>三栏信笺工作区（墨绿 · Moss）</strong> — 文件夹分组、实时未读计数与衬线信纸排版</sub>
      </td>
      <td align="center" width="50%">
        <img src="docs/screenshots/dark.png" width="440" alt="轻订三栏深色界面（夜读 Midnight）" /><br />
        <sub><strong>夜读阅读室（夜读 · Midnight）</strong> — 深炭暖金配色，首屏预注入脚本零闪烁</sub>
      </td>
    </tr>
  </table>
</div>

> **42 秒产品宣传片与交互沙盒**：访问 [项目落地页](https://davidzhanghui.github.io/easyrss/)（或在本地直接打开 [`docs/index.html`](docs/index.html)），可观看最新 1080p 产品介绍视频（[`docs/assets/easyrss-promo.mp4`](docs/assets/easyrss-promo.mp4)）并在线切换体验 10 套护眼主题、字号与行距排版。

---

## 核心功能

### 1. 三栏信笺工作区与移动端全屏阅读
- **可拖拽分栏**：侧栏 ↔ 文章列表 ↔ `.letter` 信纸阅读区，左右分栏宽度均支持拖拽调整并持久化（`PaneResizer`，双击还原默认宽度）。
- **Smart Views 与批量操作**：支持「全部文章 / 未读 / 收藏 / 稍后阅读」智能视图与实时未读计数、最新/最早排序、无限滚动加载（每页 40 条）以及批量已读/未读/收藏/删除。
- **安全净化与信纸排版**：正文经 `DOMPurify` 清洗，链接仅放行 `http(s)`，图片开启 `no-referrer` 懒加载；内置自托管衬线字体排版（`EB Garamond`、`Cormorant Garamond`、`Noto Serif SC` 等），支持收藏、稍后阅读、复制链接、Web Share 与跳转原文。
- **移动端适配**：支持抽屉侧栏、底部导航栏、独立全屏阅读路由（`/article/:articleId`）以及触屏友好的悬停操作常显策略。

### 2. 10 套编辑风护眼主题（7 浅 + 3 深）
- **7 套浅色主题**：墨绿 Moss（`#f3f1e9`）、酒红 Claret（`#f4efe7`）、藏蓝 Indigo（`#f0f2f1`）、赭石 Umber（`#f6f0e3`）、紫檀 Mulberry（`#f3eff1`）、松烟 Graphite（`#f2f2ef`）、孔雀 Teal（`#edf2f1`）。
- **3 套深色主题**：夜读 Midnight（`#23211c`）、暮蓝 Dusk（`#1b1f2a`）、深林 Forest（`#1c211d`）。
- **独立系统昼夜槽位与零闪烁**：在「跟随系统」模式下可分别指定浅色与深色槽位主题；`index.html` 在首屏绘制前同步解析并写入 `data-theme`，彻底消除白屏闪屏。

### 3. 订阅管理、OPML 迁移与智能刷新
- **多格式订阅解析**：兼容 RSS 2.0、RSS 1.0 (RDF) 与 Atom 规范，生成确定性文章 ID（`guid > link > hash(feedId+title+url)`）。
- **文件夹与 OPML 2.0**：支持添加/删除/重命名/移动订阅、一键折叠或展开全部文件夹、标准 OPML 导入导出（附带 [`docs/recommended-feeds.opml`](docs/recommended-feeds.opml) 推荐源）。
- **并发刷新与演示数据**：`refreshAll` 以 3 个 worker 并发抓取；自动刷新（`manual` / `15m`–`24h`）结合 `visibilitychange` 与 `online` 状态自动节流；首启自带演示文章（带「演示」徽标），侧栏或设置页可一键清除。

### 4. 键盘优先流转与 `⌘K` 命令面板
- **全局命令面板（`⌘K` / `Ctrl K`）**：快速检索本地文章、切换视图、切换浅/深主题或发起全局刷新。
- **Vim 风格单键快捷键**：`j` / `k` 上下篇、`o` 打开、`s` 收藏、`m` / `u` 标记已读或未读、`r` 刷新、`/` 聚焦搜索、`?` 打开快捷键帮助。

### 5. 离线 PWA 与字体自托管
- **构建期轮换缓存**：`manifest.json` + Service Worker（`public/sw.js`）缓存 App Shell，缓存名随构建号自动轮换（`easy-rss-<buildId>`），发版自动淘汰旧缓存。
- **字体全量自托管**：通过 `@fontsource`（`src/fonts.ts`）随应用打包全部中英文字体，不向 Google Fonts 等外部字体服务发起任何请求，不泄露访问者 IP。

---

## 技术架构

```mermaid
flowchart TB
    subgraph UI["界面呈现层（React 18 + Tailwind CSS v4）"]
        Top["TopBar · ThemeSwitcher<br/>⌘K 命令面板 · AddFeedModal"]
        Side["Sidebar<br/>Smart Views · 文件夹 · OPML"]
        List["ArticleList · ArticleCard<br/>无限滚动 · 批量操作"]
        Read["Reader（.letter 信纸卡片）<br/>DOMPurify 清洗 · 衬线排版"]
    end

    subgraph State["前端状态与查询层"]
        RQ["TanStack Query 5<br/>40 条/页游标分页 · 按需精确失效"]
        ZS["Zustand 5<br/>持久化设置（10 套主题）· UI 与 Toast"]
    end

    subgraph Services["RSS 抓取与解析服务层"]
        FS["FeedService & ArticleService<br/>3 并发刷新 · 去重入库"]
        FP["FetchProxy 策略层<br/>直连 (5s) → 自建代理 (10s) · 5 分钟熔断"]
        Parse["FeedParser & OPMLService<br/>RSS 2.0 / RDF / Atom · OPML 2.0"]
    end

    subgraph Local["浏览器本地持久化层"]
        IDB[("IndexedDB（Dexie 4 · v5）<br/>复合索引 · 0/1 布尔键归一化")]
        LS[("localStorage<br/>easy-rss-settings")]
    end

    subgraph Proxy["可选自建代理（server/rss-proxy）"]
        Node["零依赖 Node 透传代理<br/>Token 鉴权 · SSRF IP 固定 · /healthz"]
    end

    Top & Side & List & Read --> RQ & ZS
    RQ --> IDB
    ZS --> LS
    Side & List & Top --> FS & Parse
    FS --> FP & Parse & IDB
    FP -. "跨域回退（SSH 隧道 / TLS 反代）" .-> Node
```

### 数据层设计要点
- **复合索引游标分页**：`db.articles` 的所有列表查询直接走复合索引（`[feedId+publishedAt]`、`[isRead+publishedAt]`、`[isStarred+publishedAt]`、`[isReadLater+publishedAt]`、`publishedAt` 与 `[feedId+isRead]`），窗口之外的行不进入内存。
- **布尔标志 0/1 归一化**：IndexedDB 不支持布尔值作为索引键，写入时由 `toWire()` 统一归一化为 `0/1`（含 schema v4/v5 迁移），读取时由 `fromWire()` 还原为布尔值。
- **不覆盖用户状态**：增量刷新仅追加新文章（`bulkAdd`），绝不覆盖已读、收藏或稍后阅读标记；状态变更通过 `useInvalidate('counts', 'articles')` 精确局部刷新。

---

## 目录结构

```text
easyrss/
├── src/
│   ├── components/             # Layout、TopBar、Sidebar、ArticleList、ArticleCard、Reader、
│   │                           # ThemeSwitcher、PaneResizer、Modal、dialogs、AddFeedModal、
│   │                           # CommandPalette、ShortcutsModal、Toasts、EmptyState、SettingsPage
│   ├── pages/                  # HomePage（桌面三栏）与 ArticlePage（移动端全屏阅读）
│   ├── services/rss/           # fetcher(策略层)、parser、feedService、articleService、
│   │                           # searchService、opmlService、demoSeed
│   ├── db/database.ts          # Dexie 4 v5 数据库定义、复合索引与 Repository
│   ├── stores/appStore.ts      # Zustand 持久化设置、UI 状态与 Toast 队列
│   ├── hooks/                  # useData（TanStack Query）、useAutoRefresh、useKeyboardShortcuts、useT
│   ├── utils/                  # sanitize（DOMPurify）、helpers（stripHtml / safeHttpUrl）、build
│   ├── themes.ts               # 10 套主题注册表（7 浅 + 3 深 + 跟随系统迁移）
│   ├── i18n.ts                 # 中/英双语词条
│   ├── fonts.ts                # @fontsource 自托管字体引入
│   └── index.css               # Tailwind v4 @theme 语义 token 与三层组件样式
├── server/rss-proxy/           # 可选自建抓取代理（server.mjs、ssrf.mjs、deploy.sh）
├── public/                     # PWA manifest.json、sw.js、favicon.svg 与图标
├── docs/                       # 双语交互落地页（docs/index.html）、截图、42 秒宣传片与三比例封面
├── rss.sh                      # 可选本地管理脚本（Vite dev + SSH 代理隧道）
├── wrangler.jsonc              # Cloudflare Workers 静态托管配置（./dist via build:public）
├── SECURITY.md                 # 安全策略与 SSRF 加固指引
├── CONTRIBUTING.md             # 贡献流程与代码约定
└── package.json                # 依赖清单、脚本与配置
```

---

## 快速开始与配置

### 环境要求
- **Node.js 18+**（推荐 20+）

### 本地开发与校验
```bash
git clone https://github.com/davidzhanghui/easyrss.git
cd easyrss
npm install
npm run dev       # 启动本地开发服务器 http://localhost:3100
npm run check     # 运行 tsc + ESLint + Prettier 校验 + Vitest + Vite 构建
```

> **关于在线 Demo**：[在线 Demo](https://easy-rss.zkf15138.workers.dev) 是纯静态部署、**未配置抓取代理**，不允许浏览器跨域（CORS）的订阅源会刷新失败（内置演示数据不受影响）。如需抓取任意订阅源，请本地运行并配合下方自建代理。

### 可选：自建 CORS 抓取代理（`server/rss-proxy/`）
复制 `.env.example` 为 `.env`，修改后需重启 dev server：
```bash
VITE_RSS_PROXY=auto      # auto | direct | custom | allorigins | corslol | codetabs
VITE_RSS_PROXY_URL=https://your-proxy.example.com/?token=<TOKEN>&url={url}
```

仓库内置零第三方依赖的 Node 透传代理（默认仅监听 `127.0.0.1`）：
```bash
cd server/rss-proxy
./deploy.sh root@<你的VPS>    # 自动安装 Node、创建系统用户、注册 systemd 并健康检查
```
部署后开启 SSH 隧道（`ssh -L 18766:127.0.0.1:8765 <主机>`），或通过 `./rss.sh start` 一键拉起（在 `.env` 配置 `RSS_TUNNEL_HOST`），再设置 `VITE_RSS_PROXY=custom`。

**代理安全要点**（详见 [SECURITY.md](SECURITY.md)）：
- 支持 `x-proxy-token`（推荐）、`Authorization: Bearer` 与 `?token=` 鉴权，使用常量时间比较。
- SSRF 防护：解析出的**每个** IP 均须为公网地址，发起连接时固定到已校验 IP 以消除 DNS Rebinding 窗口，重定向逐跳复检。
- 生产环境建议通过 `RSS_PROXY_ALLOW_ORIGIN` 限制允许的前端域名，并在 nginx 中关闭或脱敏含 `?token=` 路径的访问日志。

### 部署为静态站点
```bash
npx wrangler deploy      # wrangler.jsonc 自动触发 build:public
# 部署到其他静态托管平台时：
npm run build:public     # 覆盖代理环境变量，确保产物 dist/ 不含私密 token
```

> ⚠️ Vite 会将 `.env` 中的 `VITE_*` 变量直接编译进前端 JS。切勿将含私密代理 token 的 `npm run build` 产物直接发布上线；部署前请使用 `npm run build:public` 并自检 `grep -r "<你的token>" dist` 无输出。

---

## 运行测试

项目内置 **72 项**自动化单元测试（5 个测试文件），覆盖 RSS/Atom 解析、OPML 导入导出、HTML 清洗与安全 URL 校验、`FetchProxy` 熔断降级逻辑以及 SSRF IPv4/IPv6 阻断回归：

```bash
npm test          # 单次运行全部单元测试（Vitest）
npm run check     # 完整门禁：lint + format:check + test + build
```

---

## 隐私说明、已知限制与规划

- **隐私与安全**：无账号、无后端、无遥测；正文经过 DOMPurify 清洗，仅允许 `http(s)` 链接，图片使用 `no-referrer`，字体全部本地自托管。仅演示数据中的示例文章包含演示配图，点击「清除演示数据」后不再有任何第三方静态资源请求。
- **已知限制**：浏览器无法绕过目标站点的 CORS 限制（需配合代理）；暂未提供跨设备自动同步（可使用 OPML 导入导出迁移订阅）；搜索基于 `title/snippet/author` 包含匹配。
- **后续规划**：`@tanstack/virtual` 虚拟列表、MiniSearch / Orama 全文检索、Cloudflare Worker 代理与可选同步、阅读进度记忆与正文抽取。

---

## 「轻」系列开源家族导航

| 项目 | 英文名 | 平台 / 技术栈 | 简介 | 仓库地址 | 项目落地页 |
| --- | --- | --- | --- | --- | --- |
| **轻阅** | EasyLib | iOS 17+ · SwiftUI / SwiftData | 零第三方 Swift 依赖的本地原生电子书阅读与 AI 伴读工作台 | [davidzhanghui/easylib](https://github.com/davidzhanghui/easylib) | [easylib](https://davidzhanghui.github.io/easylib/) |
| **轻游** | EasyGame | Desktop / Web · Mini-Game Hub | 轻量离线桌面小游戏合集 | [davidzhanghui/easygame](https://github.com/davidzhanghui/easygame) | [easygame](https://davidzhanghui.github.io/easygame/) |
| **轻订** | EasyRSS | Web / PWA · React 18 / IndexedDB | 纯前端本地优先信笺风 RSS 阅读器（10 套主题与自建代理） | [davidzhanghui/easyrss](https://github.com/davidzhanghui/easyrss) | [easyrss](https://davidzhanghui.github.io/easyrss/) |
| **轻邮** | EasyMail | Web / Desktop · Mail Workspace | 清爽克制的本地优先邮件归档与信笺阅读客户端 | [davidzhanghui/easymail](https://github.com/davidzhanghui/easymail) | [easymail](https://davidzhanghui.github.io/easymail/) |
| **轻吧** | EasyBar | macOS · Menu Bar Utility | 轻量原生 macOS 菜单栏工具 | [davidzhanghui/easybar](https://github.com/davidzhanghui/easybar) | [easybar](https://davidzhanghui.github.io/easybar/) |
| **轻雀** | EasyLark | Web / Desktop · Workspace Tool | 轻量高效的个人与协作效率工具 | [davidzhanghui/easylark](https://github.com/davidzhanghui/easylark) | [easylark](https://davidzhanghui.github.io/easylark/) |

---

## 参与贡献与开源协议

欢迎提交 Issue 与 Pull Request！开发规范请见 [CONTRIBUTING.md](CONTRIBUTING.md)，提交前请确保 `npm run check` 全部通过。

本项目基于 [MIT License](LICENSE) © 2026 开源。
