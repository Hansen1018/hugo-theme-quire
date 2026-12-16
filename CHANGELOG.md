# Changelog

All notable changes to this project are documented here.

## [0.1.0] - 2026-12-16

First public release. Quire starts from the Lumenveil layout code and is rebuilt around the shadcn/ui neutral token layer.

### Added

- Design tokens in `tokens.json`, generated into `assets/css/components/tokens.generated.css` by `scripts/build-tokens.mjs` (`--check` for CI). Legacy variable names (`--bg-0`, `--ink-*`, `--glass-*`, `--accent-*`) are emitted as aliases.
- Automatic light and dark modes: `:root` carries the dark palette, `[data-theme="light"]` overrides it; the system preference is used until a manual choice is saved.
- Archives board (`layouts/archives/section.html` + `archive.css`): year groups, tag and year chip filters computed from front matter, an empty state and a collapsed filter panel on mobile.
- Entertainment page built from the `douban-card` shortcodes: build-time NeoDB lookup for title, cover, year and rating, grouped by media type and filterable by type and year; the nav entry hides when the shelf is empty.
- Friends page layout, gallery shortcode (PhotoSwipe 5.4.4, captions), `douban-card` shortcode with NeoDB cover resolution and a local `cover` fallback, Bilibili/YouTube embeds, sponsor card.
- Client-side full-text search from the JSON home output; optional highlight.js 11.12.0 and KaTeX 0.19.0 rendering.
- English and Chinese READMEs with fresh light/dark, desktop/mobile screenshots of all six pages.

### Changed

- Solid token surfaces replace the glass layer across 19 stylesheets; no `backdrop-filter` remains.
- Light theme page canvas uses `--muted`, matching the companion site.
- The aurora background layer, the explore-topics home section and the taxonomy pages are gone.
- Prev/next cards use `--secondary`; archives row dividers are an explicit 12px repeating background dash; `douban-card` uses the shadcn Card radius, border and surface.
- Dark `--border` is 10% white and `--input` 15%; the light palette matches the live ui.shadcn.com values.

### Fixed

- Light-mode code blocks stay on a dark surface, so the highlighter tokens remain readable.
- The hero scroll mouse sits at the foot of the first screen again (the 100dvh hero is no longer pulled up by `-323px`).

## Earlier

- Initial import: the Lumenveil layout code brought over as the base for Quire.
