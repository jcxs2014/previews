# previews

临时预览的集中托管仓库。每份预览一个目录，入口统一为 `<slug>/index.html`，根目录 `index.html` 是索引页。

推送到 `main` 即发布（Cloudflare Pages / Workers 静态资源，无构建步骤）。

```
previews/
├── index.html          ← 索引页：所有预览的卡片列表
├── badges/             ← DAMPE Workshop 2026 会议名牌（六套版式）
│   ├── index.html
│   └── assets/         ← 三枚机构 logo + DAMPE 卫星图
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

## 部署（Cloudflare Pages）

一次性设置，之后 `git push` 到 `main` 即自动发布。

### 1. 在 Cloudflare 建项目

1. 登录 <https://dash.cloudflare.com> → 左侧 **Workers & Pages** → **Create application**
2. 选 **Pages** 标签 → **Import an existing Git repository**（部分界面显示 **Connect to Git**）
3. 选 **GitHub** → 跳转 GitHub 授权页 → 勾 **Only select repositories** → 只选 `jcxs2014/previews` → **Install & Authorize**
4. 回 Cloudflare，在仓库列表里选 `previews` → **Begin setup**

### 2. 构建参数

| 字段 | 填什么 | 说明 |
|---|---|---|
| Project name | `previews` | 决定测试地址 `previews.pages.dev`，与已有 Worker 重名会冲突 |
| Production branch | `main` | 只有 `main` 触发正式发布，其它分支只生成预览部署 |
| Framework preset | `None` | 纯静态，不套框架预设 |
| Build command | `exit 0` | 无构建步骤。留空在某些账号会 fallback 到 `npm run build` 而失败 |
| Build output directory | `/` | 站点内容就在仓库根。若保存时提示不能为根目录，改填 `.` |
| Root directory (advanced) | 留空 | 不是 monorepo |

环境变量不填。点 **Save and Deploy**。

### 3. 首次部署核对

日志出现 `Success: Your site was deployed!` 后，逐项确认：

- `https://previews.pages.dev` 索引页列出 `badges` 卡片；
- `https://previews.pages.dev/badges/` 六套名牌正常渲染，三枚 logo 与卫星图都加载出来（不是破图）；
- `curl -sI https://previews.pages.dev/badges/` 响应头含 `x-robots-tag: noindex, nofollow`。

404 的唯一常见原因：Build output directory 填成了 `public` / `dist`，而仓库里没有这两个目录。

### 4. 绑子域名

**必须在 Pages 里「添加自定义域」，不能只在 DNS 手加 CNAME** —— 少了关联那一步会一直 522。

1. 项目 → **Custom domains** → **Set up a domain**
2. 填 `previews.jcxs2014.com` → **Continue**
3. 若该域名已在同一 Cloudflare 账号托管：自动写一条 proxied CNAME，证书几分钟内自动签发，无需手工操作
4. 若域名不在 Cloudflare：按页面提示到 DNS 服务商加 `CNAME previews → previews.pages.dev`
5. 域名状态从 `Initializing` 变 `Active` 即生效

### 5. 发一份新预览

```
cp -R <源目录>/<预览>/* <slug>/
# 改根 index.html 的卡片，然后
git add -A && git commit -m "preview(<slug>): 说明" && git push
```

推送后约 1 分钟自动部署，刷新 `<域名>/<slug>/` 即可（HTML 已设 `no-cache`，不会被 CDN 缓存挡住）。

### 6. 已知的坑

- `_headers` 的路径按**站点根**写：素材在 `badges/assets/`，规则要写 `/*/assets/*`，写 `/assets/*` 不命中。
- `_headers` 与 `robots.txt` 必须落在 Build output directory 内（本仓库是根目录），否则不生效。
- 素材长缓存 7 天：**换图要换文件名**，同名覆盖看不到变化。
- 单文件上限 25 MB。
- 公开仓库直接连 Pages 即可；私有仓库需要额外安装 GitHub App 并授权，本项目不需要。
