# Changelog

All notable changes to this project are documented here.

## [Unreleased]

### Documentation

- README: added a 3000 × 1000 full-width hero banner above the title, built from the real
  Quire screenshots; the banner can be re-rendered from `docs/brand/banner.html`.
- README banner: raised the collage screenshot heights about 25% for a fuller composition.

## [0.2.0] - 2026-12-16

Adopts the shadcn/ui **Luma** style (soft rounded geometry and softer color surfaces), refreshes the Quire brand assets, and fixes the comments, like and gallery regressions found after v0.1.0.

### Added

- Luma radius scale: `--radius-2xl` / `--radius-3xl` / `--radius-4xl` (18 / 22 / 26px), alongside the existing `sm`–`xl` scale.
- Luma color tokens: `destructive-foreground`, `surface`, `surface-foreground`, `code`, `code-foreground`, `code-highlight`, `code-number`, `selection` and `selection-foreground`, shared with the companion site.
- Optional `[params.comments].emoticons` override, allowing a local emoticons JSON instead of the CDN default.

### Changed

- All buttons, icon buttons, navigation entries, dialogs, cards and the Artalk editor use `rounded-4xl` pill/soft geometry; badges, chips, tags and inputs use `rounded-3xl`; textareas, code blocks and dropdown items use `rounded-2xl`.
- Button interactions now follow Luma: muted hover surfaces, default hover at 80% primary, soft destructive variants, `translate-y-px` active press and 30% opacity ring focus.
- Cards use the Luma ring/shadow surface; inputs use `input/50` backgrounds and ring borders; search and sheet overlays get a blurred backdrop; selection uses the new selection tokens.
- Archives, pagination, friends, search, footer, sponsor tabs, 404, gallery, entertainment cards, term cards and `douban-card` now consume the Luma radii/colors; status dots use `status-online`.
- Artalk comment styling is mapped directly to shadcn semantic tokens; buttons and comment controls use Luma radii and focus rings.
- Pinned CDN libraries bumped to highlight.js 11.13.0 and KaTeX 0.19.1; new Quire logo, mark, favicon and social card; README logo spans the full width.

### Fixed

- The like widget now calls `/api/like/state` (the deployed endpoint) instead of the 404-ing `/api/like/count` and syncs the saved liked state.
- The Artalk loader retries `Artalk.js` every 5 seconds for up to a minute and on `online`, recovering after transient restarts; local emoticons avoid CSP failures.
- Missing semicolon between two IIFEs in `assets/js/main.js` no longer throws and the justified gallery layout runs.
- Active pagination and active archive tags use `--primary-foreground` in dark mode; prose links use `--primary`; search focus no longer uses hard-coded cyan.
- Cover images keep their bottom corners rounded when a caption is present, and the caption no longer adds a duplicate bottom gap.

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
