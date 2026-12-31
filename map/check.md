pass

- Link check: `python -I _tools/links.py .` passed with no broken links or inputs.
- Hugo check: `hugo --minify` succeeded; the existing Blowfish compatibility warning remains non-blocking.
- Cold walk: root `AGENTS.md` routes to `map/AGENTS.md`; content, site, publishing, and effects routes resolve to source cards.
