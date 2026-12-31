---
type: object
cluster: site
universe: live
status: verified
verified_on: 2026-12-31
verified_at: 62c5205
entity: layouts/
description: Custom Hugo templates, configuration, and portfolio CSS.
---

# Rendering and styling

Custom layouts and CSS define how Hugo content becomes the portfolio pages.

## Why this shape

The homepage, article, list, and partial templates are the rendering layer; configuration selects Blowfish behavior and the slate portfolio scheme. The source files, not this card, own those details.

## Shape

- `layouts/index.html`: homepage and featured Pico Ducky panel.
- `layouts/_default/single.html`: article rendering and per-page hero control.
- `layouts/_default/list.html`: posts, projects, and taxonomy lists.
- `layouts/partials/functions/`: feature-resource and responsive-image helpers.
- `config/_default/hugo.toml`: Blowfish, `dist`, and permalink settings.
- `config/_default/params.toml`: portfolio settings and author image.
- `assets/css/custom.css`: neutral light/dark palette and responsive styling.

Citations: `layouts/index.html:48-80`, `layouts/_default/single.html:53-74`, `layouts/_default/list.html:26-50`, `config/_default/hugo.toml:1-15`, `config/_default/params.toml:33-50`, `assets/css/custom.css:231-248`.

## Connected to

- **owns:** page rendering and presentation.
- **owned-by:** Hugo and Blowfish.
- **joins:** content sources and image assets.
- **looks-like-but-is-not:** the vendored Blowfish theme is a dependency unless the task specifically changes it.

## If you change this

- **Hits:** generated pages and the Hugo build; content may need corresponding layout or image changes.
- **Does not hit:** the deployment workflow unless publishing settings or the workflow itself change.

## Surfaces

| Surface | Role |
|---|---|
| Hugo | executes templates and configuration |
| Browser | displays rendered pages |
| People and agents | edit source templates, config, and CSS |

## See

- Source: [`layouts/index.html`](../../layouts/index.html)
- Source: [`layouts/_default/single.html`](../../layouts/_default/single.html)
- Source: [`config/_default/params.toml`](../../config/_default/params.toml)
- Source: [`assets/css/custom.css`](../../assets/css/custom.css)
