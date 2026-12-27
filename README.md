<p align="center">
  <img src="docs/brand/banner.png" alt="Quire — a quiet Hugo theme for long-form writing" width="100%" />
</p>

# Quire

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo-dark.svg">
  <img src="logo.svg" alt="Quire">
</picture>

[![build](https://img.shields.io/github/actions/workflow/status/Hansen1018/hugo-theme-quire/ci.yml?branch=main&style=flat)](https://github.com/Hansen1018/hugo-theme-quire/actions/workflows/ci.yml) [![stars](https://img.shields.io/github/stars/Hansen1018/hugo-theme-quire?style=flat)](https://github.com/Hansen1018/hugo-theme-quire/stargazers) [![release](https://img.shields.io/github/release/Hansen1018/hugo-theme-quire?style=flat)](https://github.com/Hansen1018/hugo-theme-quire/releases) [![license](https://img.shields.io/badge/license-GPL--3.0-orange?style=flat)](https://github.com/Hansen1018/hugo-theme-quire/blob/main/LICENSE) [![telegram](https://img.shields.io/badge/telegram-Hansen1018-blue?style=flat)](https://t.me/Hansen1018)

A Hugo theme for long-form writing, built on the shadcn/ui Luma style and design tokens: soft rounded geometry, neutral surfaces, automatic light and dark modes, local search, galleries and reading-first typography.

*A quire is a gathering of folded sheets — the unit a book is sewn from.*

[中文说明](README.zh.md) · [Live demo](https://blog.hansendong.top)

## Screenshots

### Light

| Home | Archives |
| --- | --- |
| ![Home — light](docs/screenshots/home.png) | ![Archives — light](docs/screenshots/archives.png) |

| Article | Entertainment |
| --- | --- |
| ![Article — light](docs/screenshots/post.png) | ![Entertainment — light](docs/screenshots/entertainment.png) |

| Friends | About |
| --- | --- |
| ![Friends — light](docs/screenshots/friends.png) | ![About — light](docs/screenshots/about.png) |

### Dark

| Home | Archives |
| --- | --- |
| ![Home — dark](docs/screenshots/home-dark.png) | ![Archives — dark](docs/screenshots/archives-dark.png) |

| Article | Entertainment |
| --- | --- |
| ![Article — dark](docs/screenshots/post-dark.png) | ![Entertainment — dark](docs/screenshots/entertainment-dark.png) |

| Friends | About |
| --- | --- |
| ![Friends — dark](docs/screenshots/friends-dark.png) | ![About — dark](docs/screenshots/about-dark.png) |

### Mobile

| Home (light) | Archives (light) |
| --- | --- |
| ![Home — mobile light](docs/screenshots/home-mobile.png) | ![Archives — mobile light](docs/screenshots/archives-mobile.png) |

| Article (light) | Entertainment (light) |
| --- | --- |
| ![Article — mobile light](docs/screenshots/post-mobile.png) | ![Entertainment — mobile light](docs/screenshots/entertainment-mobile.png) |

| Friends (light) | About (light) |
| --- | --- |
| ![Friends — mobile light](docs/screenshots/friends-mobile.png) | ![About — mobile light](docs/screenshots/about-mobile.png) |

| Home (dark) | Archives (dark) |
| --- | --- |
| ![Home — mobile dark](docs/screenshots/home-mobile-dark.png) | ![Archives — mobile dark](docs/screenshots/archives-mobile-dark.png) |

| Article (dark) | Entertainment (dark) |
| --- | --- |
| ![Article — mobile dark](docs/screenshots/post-mobile-dark.png) | ![Entertainment — mobile dark](docs/screenshots/entertainment-mobile-dark.png) |

| Friends (dark) | About (dark) |
| --- | --- |
| ![Friends — mobile dark](docs/screenshots/friends-mobile-dark.png) | ![About — mobile dark](docs/screenshots/about-mobile-dark.png) |

## Features

- Home, archives, article, entertainment, friends, about and 404 pages.
- Archive board grouped by year, with tag and year chip filters. The filter collapses behind a toggle on mobile, and rows are separated with a dashed pattern.
- Entertainment shelf built from the `douban-card` shortcodes used in your posts: titles, covers, years and ratings are resolved through NeoDB, grouped by media type and filterable by type and year. The nav entry hides itself when the shelf is empty.
- Design tokens: shadcn/ui Luma style semantic palette, radius scale through `--radius-4xl` (26px pill controls), and surface/code/selection tokens live in `tokens.json` and are compiled into `assets/css/components/tokens.generated.css` by `scripts/build-tokens.mjs`. Legacy variable names used by the component stylesheets (`--bg-0`, `--ink-1`, `--glass-bg`, `--accent-*`) are emitted as aliases.
- Luma-style UI primitives: pill buttons, rounded cards with a soft ring/shadow surface, input/textarea/dialog geometry, consistent `--ring` focus states, muted hover surfaces and soft destructive colors, in both light and dark mode.
- Light and dark modes: `:root` carries the default dark palette and `[data-theme="light"]` overrides it. The theme follows the system preference until the reader picks a mode, then remembers the choice.
- Client-side full-text search powered by Hugo's JSON home output.
- Article table of contents, reading time, word count, last-modified time, like button, back-to-top and scroll progress.
- Covers (`cover` / `cover_caption`) resolved from page-bundle resources or `static/`, and reused as `og:image` / `twitter:image`.
- Photo gallery shortcode backed by PhotoSwipe 5.4.4 (CSS grid, optional captions).
- `douban-card` shortcode: NeoDB lookup for cover art, local `cover` override and a type-icon fallback; the card uses the same neutral surface, border and radius as a shadcn Card.
- Bilibili and YouTube embed shortcodes, plus a `sponsor` card (WeChat Pay, Alipay, Ko-fi).
- Chroma syntax highlighting, opt-in highlight.js 11.13.0 and opt-in KaTeX 0.19.1 math rendering.
- Optional Artalk comments with a resilient loader (retries `Artalk.js` for up to a minute and on the `online` event), Luma-styled shadcn tokens and an optional local emoticons file via `[params.comments].emoticons`; plus a busuanzi page-view partial.
- Open Graph, Twitter Card, canonical URLs and JSON-LD; RSS, sitemap and robots.txt.
- Responsive navigation, keyboard focus states, reduced-motion support; Hugo Pipes minification and asset fingerprinting.

## Requirements

Hugo (Extended) 0.146.0 or newer. CI builds the bundled `exampleSite` with the two most recent Hugo releases.

## Install

```bash
git submodule add https://github.com/Hansen1018/hugo-theme-quire.git themes/quire
```

```toml
# hugo.toml
theme = 'quire'
```

## Configuration

Search depends on the JSON home output, and the archive and entertainment pages need matching section pages. The smallest configuration that enables everything:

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
  # highlight = 'hljs'   # load highlight.js 11.13.0 instead of Chroma styles
  # math = true          # enable KaTeX 0.19.1 rendering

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

The full reference — including comments, comments provider, social links and imaging settings — is [`exampleSite/hugo.toml`](exampleSite/hugo.toml).

## Content layout

```text
content/
├── _index.md               # home page front matter
├── about.md                # a regular page → page layout
├── archives/_index.md      # archive board (year groups + filters)
├── entertainment/_index.md # media shelf; nav entry hides when it has no items
├── friends/_index.md       # friends page
└── posts/                  # articles; one page bundle or .md per post
```

The archive and entertainment pages use the section title and description from their `_index.md`. When `entertainment` resolves no items, the page renders its empty state and the header omits the entry.

## New post

```bash
hugo new content posts/my-first-post.md
hugo server -D
```

Example front matter:

```yaml
---
title: "Hello, world"
date: 2026-08-10T10:00:00+08:00
lastmod: 2026-08-15T18:30:00+08:00
draft: false
description: "Summary shown on cards and in the page metadata."
categories: ["Notes"]
tags: ["Hugo", "Writing"]
cover: "images/hello-world.jpg"   # optional; page-bundle resource first, then static/
cover_caption: ""                 # optional; small pill under the cover image
toc: true
---
```

`cover` accepts a page-bundle resource name, a site-relative path or an external URL. When set it is used as the article thumbnail and as `og:image` / `twitter:image` (falling back to `/og.png` / `params.ogImage` for the site-wide card).

## Shortcodes

### Gallery

Put images under `static/gallery/<name>/` and call:

```md
{{< gallery "gallery/2026-tokyo" >}}
```

The shortcode renders a responsive CSS grid with PhotoSwipe for the lightbox.

Captions map to images by position, separated with `|` (a caption may therefore contain commas):

```md
{{< gallery images="a.jpg,b.jpg" captions="Arrival|Before the return" layout="justified" sort="manual" >}}
```

Captions are rendered centred under the image and stay visible without hovering; the same text becomes the image's `alt`.

- Captions only apply to the `images=` form. A directory is enumerated at build time, so no positional captions are possible.
- Extra captions are ignored; missing captions leave the remaining images without one.
- A literal `&` inside a caption breaks Hugo's shortcode parser. Avoid it (`&amp;` does not help either).

### Media card

```md
{{< douban-card id="36154853" title="好东西" year="2024"
                   director="邵艺辉" rating="8.9" cast="宋佳、钟楚曦、赵又廷"
                   synopsis="..." >}}
```

- `id` is the numeric Douban subject id (5–12 digits). It is used for the link and for the NeoDB lookup; a missing or malformed id renders a non-clickable card.
- `type` is `movie` (default), `book` or `music`.
- Cover resolution order: an explicit `cover="..."` path wins and never touches the network; otherwise NeoDB is queried for the Douban subject and the image is downloaded into the site output; if neither yields a URL the card falls back to a type icon.
- `region`, `rating` and the other parameters are rendered as fact chips / credits on the card.

### Embeds and sponsor

```md
{{< bilibili BV1xx411c7mH >}}
{{< youtube dQw4w9WgXcQ 42 >}}
{{< sponsor wechat="/images/sponsor/wechat.png" alipay="/images/sponsor/alipay.png" kofi="username" >}}
```

The Bilibili shortcode takes a BV id (optional page number); the YouTube shortcode accepts an id or a full URL (optional start time in seconds). The sponsor card defaults to `/images/sponsor/wechat.png` and `/images/sponsor/alipay.png`, and switches tabs with a pure-CSS radio group.

## Design tokens

Tokens live in `tokens.json`; the CSS is generated, never hand-edited:

```bash
node scripts/build-tokens.mjs         # write assets/css/components/tokens.generated.css
node scripts/build-tokens.mjs --check # fail if the generated file is stale
```

`tokens.json` holds the shadcn/ui Luma-style semantic palette for dark and light, the radius scale (`sm` through `4xl`) and the font stacks. Keep the semantic values in sync with the companion site (`hansen-web/tokens.json`); `themeOnly` in the file holds tokens only a blog needs.

## CSS architecture

`layouts/_partials/head.html` lists every component file explicitly in cascade order and concatenates them with `resources.Concat` into one minified, fingerprinted `main.css`. `resources.Match` is not used: it sorts alphabetically and would break the cascade.

The component order is:

1. `tokens.generated.css` — generated custom properties
2. `reset.css`, `utilities.css`
4. `header.css`, `home.css`, `page-hero.css`, `pagination.css`
5. `gallery-prose.css`, `photoswipe.css`, `embeds.css`
6. `term.css`, `article.css`, `friends.css`
7. `like.css`, `archive.css`, `toc.css`
8. `404.css`, `search.css`, `footer.css`, `back-to-top.css`, `scroll-progress.css`
9. `responsive.css`, `motion.css`, `theme-light.css`
10. `gallery.css`, `douban-card.css`, `entertainment.css`, `sponsor.css`

To add a component: create `assets/css/components/<name>.css`, add it to the slice in `layouts/_partials/head.html` at the right cascade position and keep the numbered comment in that file in sync. A missing file makes `resources.Get` fail the build.

## Development

```bash
make build-example                  # build exampleSite with hugo --minify (what CI runs)
make serve                          # build + hugo server
node scripts/build-tokens.mjs --check
python3 scripts/test-cdn-versions.py
```

## Changelog

Release notes live in [CHANGELOG.md](./CHANGELOG.md).

## License

Quire is released under the [GNU General Public License v3.0](LICENSE). The CC BY-NC-ND 4.0 badge in the default footer applies to site text; replace it with whatever fits your content.
