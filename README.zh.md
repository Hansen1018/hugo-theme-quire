<p align="center">
  <img src="docs/brand/banner.png" alt="Quire 书帖 — 面向长文写作的安静 Hugo 主题" width="100%" />
</p>

# Quire

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo-dark.svg">
  <img src="logo.svg" alt="Quire">
</picture>

[![build](https://img.shields.io/github/actions/workflow/status/Hansen1018/hugo-theme-quire/ci.yml?branch=main&style=flat)](https://github.com/Hansen1018/hugo-theme-quire/actions/workflows/ci.yml) [![stars](https://img.shields.io/github/stars/Hansen1018/hugo-theme-quire?style=flat)](https://github.com/Hansen1018/hugo-theme-quire/stargazers) [![release](https://img.shields.io/github/release/Hansen1018/hugo-theme-quire?style=flat)](https://github.com/Hansen1018/hugo-theme-quire/releases) [![license](https://img.shields.io/badge/license-GPL--3.0-orange?style=flat)](https://github.com/Hansen1018/hugo-theme-quire/blob/main/LICENSE) [![telegram](https://img.shields.io/badge/telegram-Hansen1018-blue?style=flat)](https://t.me/Hansen1018)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/K3N525V491)

面向长文写作的 Hugo 主题：基于 shadcn/ui Luma 新风格与设计令牌——柔和的大圆角几何、中性表面、自动浅色/深色模式、本地全文搜索、相册，以及以阅读为中心的排版。

*Quire（书帖）是装订一本书时的一叠折页 —— 书就是由它缝成的。*

[English](README.md) · 在线预览：<https://blog.hansendong.top>

## 截图

### 浅色模式

| 首页 | 文章 |
| --- | --- |
| ![首页 · 浅色](docs/screenshots/home.png) | ![文章归档 · 浅色](docs/screenshots/archives.png) |

| 文章页 | 娱乐 |
| --- | --- |
| ![文章页 · 浅色](docs/screenshots/post.png) | ![娱乐 · 浅色](docs/screenshots/entertainment.png) |

| 友链 | 关于 |
| --- | --- |
| ![友链 · 浅色](docs/screenshots/friends.png) | ![关于 · 浅色](docs/screenshots/about.png) |

### 深色模式

| 首页 | 文章 |
| --- | --- |
| ![首页 · 深色](docs/screenshots/home-dark.png) | ![文章归档 · 深色](docs/screenshots/archives-dark.png) |

| 文章页 | 娱乐 |
| --- | --- |
| ![文章页 · 深色](docs/screenshots/post-dark.png) | ![娱乐 · 深色](docs/screenshots/entertainment-dark.png) |

| 友链 | 关于 |
| --- | --- |
| ![友链 · 深色](docs/screenshots/friends-dark.png) | ![关于 · 深色](docs/screenshots/about-dark.png) |

### 移动端

| 首页（浅色） | 文章（浅色） |
| --- | --- |
| ![移动端首页 · 浅色](docs/screenshots/home-mobile.png) | ![移动端文章归档 · 浅色](docs/screenshots/archives-mobile.png) |

| 文章页（浅色） | 娱乐（浅色） |
| --- | --- |
| ![移动端文章页 · 浅色](docs/screenshots/post-mobile.png) | ![移动端娱乐 · 浅色](docs/screenshots/entertainment-mobile.png) |

| 友链（浅色） | 关于（浅色） |
| --- | --- |
| ![移动端友链 · 浅色](docs/screenshots/friends-mobile.png) | ![移动端关于 · 浅色](docs/screenshots/about-mobile.png) |

| 首页（深色） | 文章（深色） |
| --- | --- |
| ![移动端首页 · 深色](docs/screenshots/home-mobile-dark.png) | ![移动端文章归档 · 深色](docs/screenshots/archives-mobile-dark.png) |

| 文章页（深色） | 娱乐（深色） |
| --- | --- |
| ![移动端文章页 · 深色](docs/screenshots/post-mobile-dark.png) | ![移动端娱乐 · 深色](docs/screenshots/entertainment-mobile-dark.png) |

| 友链（深色） | 关于（深色） |
| --- | --- |
| ![移动端友链 · 深色](docs/screenshots/friends-mobile-dark.png) | ![移动端关于 · 深色](docs/screenshots/about-mobile-dark.png) |

## 主要功能

- 首页、文章归档、文章页、娱乐、友链、关于与 404 页面
- 文章归档按年份分组，支持标签与年份的 chip 筛选；移动端的筛选面板折叠成开关；行间使用虚线分隔
- 娱乐页：自动读取文章里的 `douban-card` 短代码，通过 NeoDB 补全标题、封面、年份与评分，按类型（电影 / 剧集 / 书籍 / 音乐）分组，并可按类型与年份筛选；没有条目时导航入口自动隐藏
- 设计令牌：shadcn/ui Luma 风格的语义配色、延伸到 `--radius-4xl`（26px 胶囊控件）的圆角刻度，以及 surface/code/selection 令牌放在 `tokens.json`，由 `scripts/build-tokens.mjs` 生成 `assets/css/components/tokens.generated.css`；组件样式使用的旧变量名（`--bg-0`、`--ink-1`、`--glass-bg`、`--accent-*`）以别名形式一并输出
- Luma 风格 UI 组件：胶囊按钮、带柔和 ring/阴影表面的圆角卡片、输入框 / textarea / 对话框几何、统一的 `--ring` 焦点态、muted hover 表面与柔和 destructive 色彩，浅色/深色一致
- 浅色 / 深色模式：`:root` 是默认的深色主题，`[data-theme="light"]` 覆盖它；未手动选择时跟随系统，手动切换后记住选择
- 基于首页 JSON 输出的前端全文搜索
- 文章目录、阅读时间、字数统计、最后更新时间、点赞、回到顶部与滚动进度
- `cover` 封面图 / `cover_caption` 封面说明：先查 page-bundle 资源，再查 `static/`，同时作为 `og:image` / `twitter:image`
- PhotoSwipe 5.4.4 驱动的相册短代码（CSS 网格、可选图注）
- `douban-card` 短代码：通过 NeoDB 获取封面，支持本地 `cover` 覆盖与类型图标回退；卡片沿用 shadcn Card 的中性表面、边框与圆角
- Bilibili / YouTube 嵌入短代码，以及 `sponsor` 卡片（微信、支付宝、Ko-fi）
- Chroma 代码高亮，可选 highlight.js 11.13.0 与 KaTeX 0.19.1 数学渲染
- 可选的 Artalk 评论：重连加载器（最多一分钟内重试 `Artalk.js`，并在 `online` 事件时重试）、Luma 风格的 shadcn 令牌样式，以及通过 `[params.comments].emoticons` 指定本地表情文件；另含 busuanzi 阅读量 partial
- Open Graph、Twitter Card、Canonical 与 JSON-LD；RSS、sitemap 与 robots.txt
- 响应式导航、键盘焦点样式、reduced-motion 支持；Hugo Pipes 压缩与资源指纹

## 环境要求

Hugo（Extended）0.146.0 或更新版本。CI 用最近两个 Hugo 版本构建自带的 `exampleSite`。

## 安装

```bash
git submodule add https://github.com/Hansen1018/hugo-theme-quire.git themes/quire
```

```toml
# hugo.toml
theme = 'quire'
```

## 配置

搜索依赖首页 JSON 输出，文章与娱乐页面需要对应的分节页面。能启用全部功能的最小配置：

```toml
baseURL = 'https://example.com/'
title = 'Your Site'
theme = 'quire'

[outputs]
  home = ['HTML', 'RSS', 'JSON']
  section = ['HTML', 'RSS']

[outputFormats.JSON]
  mediaType = 'application/json'
  baseName = 'index'
  isPlainText = true
  notAlternative = true

[taxonomies]
  category = 'categories'
  tag = 'tags'

[params]
  author = 'Your Name'
  initial = 'H'
  role = 'Writer · Developer'
  tagline = 'A quiet place for long-form notes.'
  mainSections = ['posts']
  since = 2024
  copyright = 'CC BY-NC-ND 4.0 DEED'
  copyright_url = 'https://creativecommons.org/licenses/by-nc-nd/4.0/'
  # highlight = 'hljs'   # 用 highlight.js 11.13.0 代替 Chroma 样式
  # math = true          # 开启 KaTeX 0.19.1 数学渲染

[menus]
  [[menus.main]]
    name = 'Home'
    pageRef = '/'
    weight = 10
  [[menus.main]]
    name = 'Archives'
    pageRef = '/archives'
    weight = 20
  [[menus.main]]
    name = 'Entertainment'
    pageRef = '/entertainment'
    weight = 30
  [[menus.main]]
    name = 'Friends'
    pageRef = '/friends'
    weight = 40
  [[menus.main]]
    name = 'About'
    pageRef = '/about'
    weight = 50
```

完整示例（含注释、评论服务、社交链接与图片设置）见 [`exampleSite/hugo.toml`](exampleSite/hugo.toml)。

## 目录结构

```text
content/
├── _index.md               # 首页 front matter
├── about.md                # 普通页面 → page 布局
├── archives/_index.md      # 文章归档（年份分组 + 筛选）
├── entertainment/_index.md # 娱乐清单；没有条目时导航入口隐藏
├── friends/_index.md       # 友链页
└── posts/                  # 文章；每篇一个 page bundle 或 .md
```

文章与娱乐页面使用各自 `_index.md` 的标题和描述。`entertainment` 没有解析到条目时，页面渲染空状态，页头导航也不显示该项。

## 新建文章

```bash
hugo new content posts/my-first-post.md
hugo server -D
```

示例 Front Matter：

```yaml
---
title: "你好世界"
date: 2026-08-10T10:00:00+08:00
lastmod: 2026-08-15T18:30:00+08:00
draft: false
description: "摘要，会在文章卡片和页面元信息中显示。"
categories: ["笔记"]
tags: ["Hugo", "写作"]
cover: "images/hello-world.jpg"   # 可选；先查 page-bundle 资源，再查 static/
cover_caption: ""                 # 可选；封面图下方的小药丸说明
toc: true
---
```

`cover` 接受 page-bundle 资源名、站点相对路径或外链。设置后会作为文章缩略图，并作为 `og:image` / `twitter:image`（站点级卡片回退到 `/og.png` 或 `params.ogImage`）。

## 短代码

### 相册

把图片放进 `static/gallery/<name>/`，然后在文章中：

```md
{{< gallery "gallery/2026-tokyo" >}}
```

短代码会渲染响应式 CSS 网格，并使用 PhotoSwipe 提供大图浏览。

图注按位置对应图片，以 `|` 分隔（因此图注内部可以包含逗号）：

```md
{{< gallery images="a.jpg,b.jpg" captions="傍晚抵达|返程之前" layout="justified" sort="manual" >}}
```

图注显示在图片下方居中，无需悬停；同样的文字会作为图片的 `alt`。

- 图注仅适用于 `images=` 形式；目录形式在构建时枚举文件，无法按位置附加图注。
- 多余的图注会被忽略；图注少于图片时，剩余图片不显示图注。
- 图注中的字面量 `&` 会让 Hugo 短代码解析器报错，请避免使用（`&amp;` 也无效）。

### 媒体卡片

```md
{{< douban-card id="36154853" title="好东西" year="2024"
                   director="邵艺辉" rating="8.9" cast="宋佳、钟楚曦、赵又廷"
                   synopsis="..." >}}
```

- `id` 是数字的豆瓣条目 id（5–12 位），用于生成链接和查询 NeoDB；缺失或格式不对时渲染为不可点击的卡片。
- `type` 取 `movie`（默认）、`book` 或 `music`。
- 封面解析顺序：显式 `cover="..."` 优先且不访问网络；其次通过 NeoDB 查询豆瓣条目并把图片下载到站点输出；两者都拿不到时回退到类型图标。
- `region`、`rating` 等参数渲染为卡片上的事实 chip 与演职员信息。

### 嵌入与赞助

```md
{{< bilibili BV1xx411c7mH >}}
{{< youtube dQw4w9WgXcQ 42 >}}
{{< sponsor wechat="/images/sponsor/wechat.png" alipay="/images/sponsor/alipay.png" kofi="username" >}}
```

Bilibili 短代码接收 BV 号（可选页码）；YouTube 短代码接收 id 或完整 URL（可选起始秒数）。赞助卡片默认读取 `/images/sponsor/wechat.png` 与 `/images/sponsor/alipay.png`，页签切换用纯 CSS radio 实现。

## 设计令牌

令牌定义在 `tokens.json`，CSS 由脚本生成，不要手改：

```bash
node scripts/build-tokens.mjs         # 写入 assets/css/components/tokens.generated.css
node scripts/build-tokens.mjs --check # 生成文件过期时失败
```

`tokens.json` 里是深浅两套 shadcn/ui Luma 风格语义配色、圆角刻度（`sm` 到 `4xl`）和字体栈。语义值需与配套站点（`hansen-web/tokens.json`）保持一致；文件里的 `themeOnly` 放只有博客才需要的令牌。

## CSS 组件架构

`layouts/_partials/head.html` 按 cascade 顺序显式列出每个组件文件，再用 `resources.Concat` 合并成一个压缩并带指纹的 `main.css`。不使用 `resources.Match`：它按字母排序，会打乱 cascade。

组件顺序：

1. `tokens.generated.css` —— 生成的自定义属性
2. `reset.css`、`utilities.css`
4. `header.css`、`home.css`、`page-hero.css`、`pagination.css`
5. `gallery-prose.css`、`photoswipe.css`、`embeds.css`
6. `term.css`、`article.css`、`friends.css`
7. `like.css`、`archive.css`、`toc.css`
8. `404.css`、`search.css`、`footer.css`、`back-to-top.css`、`scroll-progress.css`
9. `responsive.css`、`motion.css`、`theme-light.css`
10. `gallery.css`、`douban-card.css`、`entertainment.css`、`sponsor.css`

添加新组件：新建 `assets/css/components/<name>.css`，在 `layouts/_partials/head.html` 的 slice 里按 cascade 位置加入，并同步更新该文件顶部的编号注释。文件缺失会让 `resources.Get` 直接让构建失败。

## 开发

```bash
make build-example                  # 用 hugo --minify 构建 exampleSite（CI 跑的就是这个）
make serve                          # 构建 + hugo server
node scripts/build-tokens.mjs --check
python3 scripts/test-cdn-versions.py
```

## 更新日志

版本说明见 [CHANGELOG.md](./CHANGELOG.md)。

## 许可

Quire 主题以 [GNU General Public License v3.0](LICENSE) 发布。默认页脚的 CC BY-NC-ND 4.0 徽标用于站点文字内容，请按需要替换为适合你的许可协议。
