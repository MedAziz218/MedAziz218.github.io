---
type: object
cluster: publishing
universe: live
status: verified
verified_on: 2026-12-31
verified_at: 62c5205
entity: .github/workflows/hugo.yaml
description: GitHub Actions build and GitHub Pages deployment.
---

# Publishing

Publishing is the GitHub Actions movement from a push to a built `dist/` artifact and a GitHub Pages deployment.

## Why this shape

Local Hugo preview and remote deployment are different movements. The workflow is the source of truth for the remote path.

## Shape

- Pushes to `main` and `workflow_dispatch` trigger the workflow.
- The build installs Hugo 0.170.1, runs `hugo --gc --minify`, and uploads `./dist`.
- The deploy job publishes through GitHub Pages.
- `dist/` is generated and gitignored, not authored content.

Citations: `.github/workflows/hugo.yaml:5-9`, `.github/workflows/hugo.yaml:43-67`, `config/_default/hugo.toml:6`, `.gitignore:9`.

## Connected to

- **owns:** build and deployment automation.
- **owned-by:** GitHub Actions and GitHub Pages.
- **joins:** content and rendering sources through the Hugo build.
- **looks-like-but-is-not:** a local `hugo server` preview is not the deployment workflow.

## If you change this

- **Hits:** pushes to `main`, the build artifact path, and deployment behavior when the workflow changes.
- **Does not hit:** authored Markdown directly; content changes reach publishing through the build.

## Surfaces

| Surface | Role |
|---|---|
| GitHub Actions | builds and deploys |
| GitHub Pages | serves the published site |
| People and agents | inspect or modify the workflow |

## See

- Source: [`.github/workflows/hugo.yaml`](../../.github/workflows/hugo.yaml)
- Source: [`config/_default/hugo.toml`](../../config/_default/hugo.toml)
