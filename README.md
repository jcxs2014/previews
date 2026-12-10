# previews

临时预览的集中托管仓库。每份预览一个目录，入口统一为 `<slug>/index.html`，根目录 `index.html` 是索引页。

站点是 Cloudflare Worker + Static Assets，无构建步骤。**已接 Cloudflare Git 集成**（2026-11-30）：
`git push` 到 `main` 自动构建发布，实测约 70–80 秒上线。手动 `npx wrangler deploy` 留作兜底。

```
previews/
├── index.html          ← 索引页：所有预览的卡片列表
├── badges/             ← DAMPE Workshop 2026 会议名牌
│   ├── index.html      ← 六套版式样张（每套 4 人）+ 全量成品下载区
│   ├── badge-set-a.html / badge-set-a.pdf   ← 全量 54 人 · 方案 A（网页 + 送印 PDF，15 页）
│   ├── …               ← 同构 6 组：a / b / c / d / e / f
│   ├── badge-set-e-duplex.html / .pdf       ← 方案 E 双面版：30 页，正背同版式，双面长边翻转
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
| `badges/` | DAMPE Workshop 2026 会议名牌：六套版式样张（每套 4 人，实尺 95×138 mm / A4 四张一页）＋**全量成品 54 人 × 六套**，每套**只发一个文件**：一份网页预览 + 一份 15 页 PDF（54 = 13 × 4 + 2 → 第 14 页 2 真人 + 2 张空白卡，**第 15 页整页 4 张空白手写卡**；现场补名按页范围只打第 15 页）。原先分开的 `badge-writein-*` 单独一页版已于 2026-12-10 并入主 PDF 并从本站移除。另有 **方案 E 双面版** `badge-set-e-duplex.html/.pdf`（30 页：15 张纸正背交错，**两面同一套版式**，背面页列序已按长边翻转镜像，打印时选「双面 · 长边翻转」即可对齐） | `Sites/Workbuddy-Local/Indico2026/badges/`（`名牌方案-预览.html`、`badge-set-*.html/.pdf`） | 2026-12-10 |

全量成品由 `Indico2026/tools/gen_badge_sets.py` 生成：读 `accommodation/data/registrations261209.csv`（60 行；剔除已取消的 #25，以及 #56/#57/#59/#60/#61 五位只出资或不出卡的 INFN-PG 同事，#58 按需保留），
按单位分组排序，逐张按 content 宽度自适应字号，再用 headless Chrome 打印成 A4 PDF。
**源项目里的文件名与这里一致**（`badge-set-<a…f>.html/.pdf`），所以 `cp` 过来即可，不需要改名。

## 新增一份预览

1. 建目录 `mkdir <slug> && cd <slug>`，`assets/` 放图片，入口命名为 `index.html`；
2. 根目录 `index.html` 里复制一张 `.card`，改标题、标签、日期、描述与 `href`；
3. 提交推送：

```
git add -A && git commit -m "preview(<slug>): 说明" && git push
```

## 约定

- **只放「已经决定要发出去看」的预览**。邀请函、内部数据核对表这类材料不进本仓，也不在这里留副本——本站是公开可访问的（只是加了 `noindex`，不等于有访问控制）。
- **含真实姓名的页要知道这是个缺口**：`badges/badge-set-*.html/.pdf` 里是 56 位参会者的真名与单位，由`noindex` + 不可猜的域名遮着，**只当组内流转用，不要贴进公开群或写进公开文档**。真要对外发，先只发 PDF，或把姓名换成占位符再发。
- **目录名用英文短 slug**（`badges`、`poster`、`timetable`），中文名放在标题里。链接里出现中文会被百分号编码，发给别人容易断。
- **入口一律 `index.html`**，这样 URL 是 `<域名>/<slug>/`，不用记文件名。
- **素材只放页面真正引用的**。工作副本（psd、未用到的备选图、原始大图）留在源项目里，不进本仓库。
- **本仓库是发布副本，不是编辑地**。版式改动在源项目里做，改完覆盖到这里，避免两份各自演化。
- 单文件不要超过 25 MB（Cloudflare 限制）。
- **页面默认英文**，右上角可切中文；`?lang=zh` 直接进中文，`?lang=en` 显式指定英文。**语言状态只记在 URL 里**（切按钮会改写地址栏，不写 `localStorage`）——这样刷新保持、分享出去也带着状态，不会出现"本机点过中文，之后打开都是中文"的困惑。
- **静态 `<title>` 与 `og:` 标签必须是英文**。链接预览卡片、搜索爬虫、`curl` 都不执行 JS，只读这几个标签；页面正文靠脚本切语言，抓取端看到的永远是源码里的静态文本。
- **给参会者/印厂直接看的子页面（如 `badges/badge-set-*`）可见文字一律英文**：这类页面没有语言切换，中文只留在注释里，不留在 `<h1>`、`.meta` 等会渲染的地方。

## 部署（Cloudflare Workers + Static Assets）

线上是 **Worker**（`previews.jcxs2014.workers.dev`，自定义域 `previews.natoms.dpdns.org`），不是 Pages。
判据：Pages 会给响应加 `x-server: Cloudflare Pages`，本站在线响应里没有这个头；且 `previews.pages.dev`
已被他人占用（指向 `mahdi.pages.dev`）。

**现状（2026-11-30 14:40 接通）：已接 Git 集成。** `git push` 到 `main` 会触发 `Workers Builds: previews`，
推完约 70–80 秒线上就能看到新内容。首次验证用的是「空提交 + 一行 HTML 注释探针」，探针出现在首页即判定成功。

### 仓库侧必须有的三样（已在库）

| 文件 | 作用 | 缺了会怎样 |
|---|---|---|
| `wrangler.jsonc` | 声明 `name: "previews"` 与 `assets.directory: "."` | 没有它，`wrangler deploy` 会走"自动配置"并开一个 PR 让你合并；即使合并，生成的 name 也不是 `previews`，子域名不跟着走 |
| `.assetsignore` | 屏蔽 `.git`、`README.md`、`wrangler.jsonc` 等 | 整棵仓库树都会被当静态资源公开，`.git/index`、`.git/config` 都能被下载 |
| `_headers` / `robots.txt` | 不索引、HTML 不缓存 | 必须在 `assets.directory` 内（即仓库根）才生效 |

### Git 集成怎么接（已接好，留档）

1. dash.cloudflare.com → **Workers & Pages** → 点 Worker `previews`
2. **Settings** → **Build**（旧界面叫 **Builds**）→ **Connect** / **Connect a repository**
3. 选 **GitHub**；授权页勾 **Only select repositories**，只选 `jcxs2014/previews`
4. 分支 `main`，**Build command 留空**（无构建步骤），**Deploy command** 用默认 `npx wrangler deploy`
5. 保存；若出现 **Retry deployment / Start build**，点一次立刻验证

**别用 `/hooks` 判断连没连**：Workers Builds 走 GitHub App，App 的安装不写进仓库 webhook，
`gh api repos/jcxs2014/previews/hooks` 永远是空的。可靠判据是 check-run：

```
gh api repos/jcxs2014/previews/commits/$(git rev-parse HEAD)/check-runs \
  --jq '.check_runs[] | "\(.name) \(.status) \(.conclusion)"'
```

应出现 `Workers Builds: previews completed success`，`details_url` 直接指向该次构建日志。

### 手动发布（兜底）

面板构建挂了、或要发一个没进 git 的版本时：

```
npx wrangler@latest deploy      # 在仓库根执行，读 wrangler.jsonc
```

打的是同一个 Worker、同一个自定义域。日志里 `Uploaded N files` 应为个位数，且不含 `.git`。

### 每次推送后核对

- check-run 是 `Workers Builds: previews completed success`（见上）
- 构建日志里 `Uploaded N files` 约 21（8 个页面/资源 + 6 份全量 HTML + 6 份 PDF），且**不含 `.git`**（含了说明 `.assetsignore` 没生效）
- `curl -s https://previews.natoms.dpdns.org/badges/ | grep -c data-i18n` → 应大于 50
- `curl -sI https://previews.natoms.dpdns.org/badges/ | grep -i x-robots-tag` → 应有 `noindex`
- `curl -s -o /dev/null -w '%{http_code}' https://previews.natoms.dpdns.org/.git/config` → 必须是 **404**
- 全量成品：`curl -sI https://previews.natoms.dpdns.org/badges/badge-set-f.pdf` → **200**、`content-type: application/pdf`、`content-length` ≈ 2.0 MB
- 网页版张数：`curl -s https://previews.natoms.dpdns.org/badges/badge-set-a.html | grep -c 'class="badge b-a"'` → **56**（56 真人，无空白卡）

### 发一份新预览

```
cp -R <源目录>/<预览>/* <slug>/
# 改根 index.html 的卡片，然后
git add -A && git commit -m "preview(<slug>): 说明" && git push
```

约 1 分钟自动发布，刷新 `<域名>/<slug>/` 即可（HTML 是 `max-age=0, must-revalidate`，不会被 CDN 挡住）。

### 已知的坑

- **`assets.directory` 是仓库根，wrangler 不自动排除 `.git`。** 这不是理论风险：同配置的 auto-web
  （`auto-web.jcxs2014.workers.dev`）实测 `.git/index`（67 KB）、`.git/config`、`.git/logs/HEAD`
  全部返回 200。新增任何 Worker 项目都要带 `.assetsignore`。
- `_headers` 路径按**站点根**写：`/badges/assets/*`，写成 `/assets/*` 不命中；中间通配 `/*/assets/*` 有被判非法规则的风险，宁可每个预览写一行。
- `_headers` 里同一响应命中多条 `Cache-Control` 规则时值会被**逗号拼接**，产生冲突指令且不报错。要覆盖就先用 `! Cache-Control` 摘掉。
- 素材长缓存 7 天：**换图要换文件名**，同名覆盖看不到变化。
- 直链 `.html` 会先 **307** 跳到无扩展名路径（Workers Static Assets 默认 `html_handling` 是 auto-trailing-slash，
  `/badges/badge-set-a.html` → `/badges/badge-set-a`）。浏览器跟着跳，不影响使用；但要 `curl` 核验内容记得加 `-L`，
  否则拿到的是空 body。PDF 不走这条规则。
- 单文件上限 25 MB（Free 计划单次部署上限 20,000 个文件）。
