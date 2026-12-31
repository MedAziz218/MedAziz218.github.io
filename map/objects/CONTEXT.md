# Objects — source-of-truth nouns

One job: keep cards for content, rendering, and publishing without copying their contents.

## Inputs
- Reference (every run): `../../content/`
- Reference (every run): `../../layouts/`
- Reference (every run): `../../assets/`
- Reference (every run): `../../config/`
- Reference (every run): `../../.github/workflows/hugo.yaml`

Do NOT load the whole repository or generated `dist/` for routine map maintenance.

## Process
1. Copy `_templates/object.md` for a new real noun; fill citations and status.
2. Link to source files and do not create empty cards.
3. From `map/`, regenerate `objects/_index.md` with `python -I _tools/index.py objects`.

## Outputs
- `objects/content.md`, `objects/site.md`, and `objects/publishing.md`.

## Check
Every card has a resolving source link and first-order Hits/Does not hit. Run the link checker after changes.
