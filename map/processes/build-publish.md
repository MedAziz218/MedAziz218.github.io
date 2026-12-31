---
type: process
status: verified
verified_on: 2026-12-31
verified_at: 62c5205
consumes: [../objects/content.md, ../objects/site.md]
produces: [../../dist/]
---

# Build and publish the Hugo site

This is the movement from authored content and rendering sources to a local Hugo build and, when pushed, a GitHub Pages deployment.

## Input → Movement → Output

Content, layouts, assets, and configuration are inputs. Hugo builds them into `dist/`; the GitHub Actions workflow uploads that artifact and deploys it to Pages.

## Why this shape

The workflow is the real repeating movement. Keeping local preview separate from deployment avoids treating a local server as proof of publication.

## Steps

1. Edit the relevant content or rendering source; see `WRITING.md:34-38` for the writing workflow.
2. From the repository root, run `hugo --minify`; `config/_default/hugo.toml:6` sets `dist` as the publish directory.
3. Push to `main` or use `workflow_dispatch`; `.github/workflows/hugo.yaml:43-67` builds, uploads, and deploys.

## If you change this

- **Hits:** content or rendering sources through the build, and the workflow through deployment.
- **Does not hit:** the map cards themselves; they are navigation, not site source.

## Surfaces

| Surface | Role |
|---|---|
| Local Hugo | builds and previews |
| GitHub Actions | builds and deploys |
| People and agents | run or inspect the process |

## See

- Objects: [content](../objects/content.md), [site](../objects/site.md)
- Source: [`.github/workflows/hugo.yaml`](../../.github/workflows/hugo.yaml)
