# previews

临时预览的集中托管仓库。每份预览一个目录，入口统一为 `<slug>/index.html`，根目录 `index.html` 是索引页。

推送到 `main` 即发布（Cloudflare Workers + Static Assets，无构建步骤）。

```
previews/
├── index.html          ← 索引页：所有预览的卡片列表
├── badges/             ← DAMPE Workshop 2026 会议名牌（六套版式）
│   ├── index.html
│   └── assets/         ← 三枚机构 logo + DAMPE 卫星图
├── wrangler.jsonc      ← Worker 名与静态资源目录（Git 构建要用）
├── .assetsignore       ← 屏蔽 .git 等，别让仓库元数据变成公开资源
├── _headers            ← 不索引 / 缓存策略
├── robots.txt
└── README.md
```

## 现有预览

| 目录 | 内容 | 来源 | 日期 |
|---|---|---|---|
| `badges/` | DAMPE Workshop 2026 会议名牌，六套版式实尺预览，95×138 mm / A4 四张一页 | `Sites/Workbuddy-Local/Indico2026/badges/名牌方案-预览.html` | 2026-11-30 |

## 新增一份预览

1. 建目录 `mkdir <slug> && cd <slug>`，`assets/` 放图片，入口命名为 `index.html`；
2. 根目录 `index.html` 里复制一张 `.card`，改标题、标签、日期、描述与 `href`；
3. 提交推送：

```
git add -A && git commit -m "preview(<slug>): 说明" && git push
```

## 约定

- **目录名用英文短 slug**（`badges`、`poster`、`timetable`），中文名放在标题里。链接里出现中文会被百分号编码，发给别人容易断。
- **入口一律 `index.html`**，这样 URL 是 `<域名>/<slug>/`，不用记文件名。
- **素材只放页面真正引用的**。工作副本（psd、未用到的备选图、原始大图）留在源项目里，不进本仓库。
- **本仓库是发布副本，不是编辑地**。版式改动在源项目里做，改完覆盖到这里，避免两份各自演化。
- 单文件不要超过 25 MB（Cloudflare 限制）。
- **页面自带中英切换**：右上角按钮，链接加 `?lang=en` 直接进英文；选择存在 `localStorage`，同站各页共用。名牌页这类要发给外方看的，直接发带参数的链接。

## 部署（Cloudflare Workers + Static Assets，Git 集成）

线上是 **Worker**（`previews.jcxs2014.workers.dev`，自定义域 `previews.natoms.dpdns.org`），不是 Pages。
判据：Pages 会给响应加 `x-server: Cloudflare Pages`，本站在线响应里没有这个头；且 `previews.pages.dev`
已被他人占用（指向 `mahdi.pages.dev`）。

一次性接好后，`git push` 到 `main` 即自动构建发布。

### 仓库侧必须有的三样（已在库）

| 文件 | 作用 | 缺了会怎样 |
|---|---|---|
| `wrangler.jsonc` | 声明 `name: "previews"` 与 `assets.directory: "."` | 没有它，`wrangler deploy` 会走"自动配置"并开一个 PR 让你合并；即使合并，生成的 name 也不是 `previews`，子域名不跟着走 |
| `.assetsignore` | 屏蔽 `.git`、`README.md`、`wrangler.jsonc` 等 | 整棵仓库树都会被当静态资源公开，`.git/index`、`.git/config` 都能被下载 |
| `_headers` / `robots.txt` | 不索引、HTML 不缓存 | 必须在 `assets.directory` 内（即仓库根）才生效 |

### 1. 连 Git（这步不在仓库里，只能在面板做）

仓库上现在**没有任何 webhook**，所以推送不会触发构建。检查命令：

```
gh api repos/jcxs2014/previews/hooks --jq '.[].config.url'
```

空输出 = 没连上。连法：

1. dash.cloudflare.com → **Workers & Pages** → 点 Worker `previews`
2. **Settings** → **Build**（旧界面叫 **Builds**）
3. 点 **Connect** / **Connect a repository** → 选 **GitHub** → 授权页勾
   **Only select repositories**，只选 `jcxs2014/previews`
4. 分支填 `main`，**Build command 留空**，**Deploy command** 用默认 `npx wrangler deploy`
5. 保存。若界面上有 **Retry deployment / Start build**，点一次立刻验证

连好后再跑一次上面那条命令，应输出 Cloudflare 的 webhook 地址。

### 2. 首次构建核对

- 构建日志里能看到 `Uploaded N files`，且 **N 里不含 `.git`**（含了说明 `.assetsignore` 没生效）
- `curl -s https://previews.natoms.dpdns.org/badges/ | grep -c data-i18n` → 应大于 50
- `curl -sI https://previews.natoms.dpdns.org/badges/ | grep -i x-robots-tag` → 应有 `noindex`
- `curl -s -o /dev/null -w '%{http_code}' https://previews.natoms.dpdns.org/.git/config` → 必须是 **404**

### 3. 发一份新预览

```
cp -R <源目录>/<预览>/* <slug>/
# 改根 index.html 的卡片，然后
git add -A && git commit -m "preview(<slug>): 说明" && git push
```

约 1 分钟自动发布，刷新 `<域名>/<slug>/` 即可（HTML 是 `max-age=0, must-revalidate`，不会被 CDN 挡住）。

### 4. 已知的坑

- **`assets.directory` 是仓库根，wrangler 不自动排除 `.git`。** 这不是理论风险：同配置的 auto-web
  （`auto-web.jcxs2014.workers.dev`）实测 `.git/index`（67 KB）、`.git/config`、`.git/logs/HEAD`
  全部返回 200。新增任何 Worker 项目都要带 `.assetsignore`。
- `_headers` 路径按**站点根**写：`/badges/assets/*`，写成 `/assets/*` 不命中；中间通配 `/*/assets/*` 有被判非法规则的风险，宁可每个预览写一行。
- `_headers` 里同一响应命中多条 `Cache-Control` 规则时值会被**逗号拼接**，产生冲突指令且不报错。要覆盖就先用 `! Cache-Control` 摘掉。
- 素材长缓存 7 天：**换图要换文件名**，同名覆盖看不到变化。
- 单文件上限 25 MB（Free 计划单次部署上限 20,000 个文件）。
