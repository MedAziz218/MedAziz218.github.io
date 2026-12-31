# Portfolio ICM system map

One job: keep a small, cited graph of the existing repository so an agent can choose the right source and see first-order impacts.

## Inputs
- Reference (every run): `../WRITING.md`
- Reference (every run): `../content/`
- Reference (every run): `../layouts/`
- Reference (every run): `../assets/`
- Reference (every run): `../config/`
- Reference (every run): `../.github/workflows/hugo.yaml`

Do NOT load generated `dist/` or the whole Blowfish theme unless the task specifically involves the theme.

## Process
1. Route through `AGENTS.md` and open only the relevant object or process card.
2. Read the cited source before editing it.
3. Use `effects/CONTEXT.md` for first-order impacts.
4. From `map/`, regenerate indexes with `python -I _tools/index.py objects processes`.
5. From `map/`, check links with `python -I _tools/links.py .`.

## Outputs
- Map cards and generated `_index.md` files. The Hugo source files remain unchanged.

## Check
Run the link checker and a cold walk: the entry file plus at most two reads must locate content, rendering, or publishing. A broken link stops the run.
