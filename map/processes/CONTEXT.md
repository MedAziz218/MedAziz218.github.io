# Processes — build and publish

One job: record the real movement from source changes to a checked Hugo build and deployment.

## Inputs
- Working (this run): `../../content/`
- Reference (every run): `../../layouts/`
- Reference (every run): `../../assets/`
- Reference (every run): `../../config/_default/hugo.toml`
- Reference (every run): `../../.github/workflows/hugo.yaml`

Do NOT load the entire theme or generated `dist/` unless the build specifically requires them.

## Process
1. Edit only the relevant source area named by the object cards.
2. From the repository root, run `hugo --minify` for a local build check.
3. For publishing, push to `main` or run the workflow manually; GitHub Actions builds and deploys.

## Outputs
- Local generated `dist/` and, when the workflow succeeds, the GitHub Pages site.

## Check
A local run requires a successful Hugo build. Publishing requires the GitHub Actions build and deploy jobs to complete. A failure stops the run.
