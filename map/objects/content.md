---
type: object
cluster: content
universe: live
status: verified
verified_on: 2026-12-31
verified_at: 62c5205
entity: content/
description: Authored Markdown and adjacent images for About, posts, and projects.
---

# Content sources

The site’s authored content is stored in Markdown and adjacent images; the map points to these files rather than duplicating them.

## Why this shape

Posts, projects, and About are Hugo content, while `WRITING.md` is the writing guide. Keeping one source home prevents the map from becoming a second copy.

## Shape

- `content/about.md`: biography and profile links.
- `content/posts/<slug>/index.md`: post front matter and body, with images beside it.
- `content/projects/_index.md`: projects page content and images.
- `content/posts/reelbox/index.md`: a draft (`draft: true`).

Citations: `content/about.md:7-11`, `content/posts/pico-ducky/index.md:1-14`, `content/projects/_index.md:7-19`, `content/posts/reelbox/index.md:1-9`.

## Connected to

- **owns:** authored content and images.
- **owned-by:** the Hugo content model.
- **joins:** rendering templates and featured-project settings.
- **looks-like-but-is-not:** `dist/` is generated output, not source.

## If you change this

- **Hits:** the Hugo build and templates that render the content; the featured panel when featured-project settings or image resources change.
- **Does not hit:** the GitHub Actions deployment configuration unless the publishing workflow itself changes.

## Surfaces

| Surface | Role |
|---|---|
| Hugo | reads content and images |
| People and agents | edit source Markdown |
| Generated site | displays content |

## See

- Source: [`content/about.md`](../../content/about.md)
- Source: [`content/projects/_index.md`](../../content/projects/_index.md)
- Guide: [`WRITING.md`](../../WRITING.md)
