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

## 部署

Cloudflare Pages 连接本仓库：

- Framework preset：`None`
- Build command：留空
- Build output directory：`/`

或在 Workers 里挂 Static Assets，`assets.directory` 指向仓库根目录。
