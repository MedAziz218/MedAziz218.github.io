# Map schema

Closed node types are `object` and `process`. Universes are `live`, `leftover`, and `ghost`.

Use lowercase kebab-case slugs for cards. Generated `_index.md` files are rebuilt by `_tools/index.py`, never hand-edited.

Object cards cite the owning source with repository-relative `path:line`; `status: verified` requires a date, branch or commit, and citations. Markdown links are relative to the card. The repository remains the source of truth.
