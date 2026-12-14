# Quire

[![build](https://img.shields.io/github/actions/workflow/status/Hansen1018/hugo-theme-quire/ci.yml?branch=main&style=flat)](https://github.com/Hansen1018/hugo-theme-quire/actions/workflows/ci.yml) [![stars](https://img.shields.io/github/stars/Hansen1018/hugo-theme-quire?style=flat)](https://github.com/Hansen1018/hugo-theme-quire/stargazers) [![license](https://img.shields.io/badge/license-GPL--3.0-orange?style=flat)](https://github.com/Hansen1018/hugo-theme-quire/blob/main/LICENSE) [![telegram](https://img.shields.io/badge/telegram-Hansen1018-blue?style=flat)](https://t.me/Hansen1018)

A Hugo theme for long-form writing, built on design tokens: restrained neutral surfaces, automatic light and dark modes, search, galleries, reading-first typography.

*A quire is a gathering of folded sheets — the unit a book is sewn from.*

[中文说明](README.zh.md)

## Status

Quire starts from the Lumenveil layout code (same templates, same content model) and is being converted to a neutral, token-driven design language. Until that pass lands, the visual skin is still the inherited one — the structure, shortcodes, search and gallery work as documented below.

## Install

```bash
git submodule add https://github.com/Hansen1018/hugo-theme-quire themes/quire
```

```toml
# hugo.toml
theme = 'quire'
```

## Design tokens

Tokens live in `tokens.json`; the CSS is generated, never hand-edited:

```bash
node scripts/build-tokens.mjs         # write assets/css/components/tokens.generated.css
node scripts/build-tokens.mjs --check # fail if the generated file is stale
```

## License

GPL-3.0. See [LICENSE](./LICENSE).
