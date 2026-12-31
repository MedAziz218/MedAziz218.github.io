# MedAziz portfolio ICM map

This map helps agents navigate and safely change the existing Hugo portfolio. It does not replace the source files.

## Where things live

| Area | Source | Map |
|---|---|---|
| Authored content | `../content/` | [Content object](objects/content.md) |
| Rendering and styling | `../layouts/`, `../assets/`, `../config/` | [Site object](objects/site.md) |
| Publishing | `../.github/workflows/hugo.yaml` | [Publishing object](objects/publishing.md) and [build-publish process](processes/build-publish.md) |
| Change impact | The source files named by the cards | [Effects index](effects/CONTEXT.md) |

## Route by task

| If | Go to | Then stop at |
|---|---|---|
| Editing a post, project, or About page | [Content object](objects/content.md) | Hugo build check |
| Changing templates, styles, or configuration | [Site object](objects/site.md) | Hugo build and visual check |
| Building or publishing | [Build-publish process](processes/build-publish.md) | Local build or GitHub Actions result |
| Asking what a change hits | [Effects index](effects/CONTEXT.md) | First-order hits and non-hits |

## The one rule

Read the source named by a card before editing it. The map is a catalog, not a second source of truth.
