# AGENTS.md

## Project

MkDocs Material site for personal brag documents. Content is Markdown in `docs/`. No application code.

## Commands

```bash
mise run serve      # local dev server (http://127.0.0.1:8000)
mise run sync       # uv sync (install deps)
mise run export     # freeze deps to requirements.txt (required before commit if deps changed)
```

## Adding a new year

1. Copy `TEMPLATE.md` → `docs/YYYY.md`
2. Add an entry to `nav` in `mkdocs.yml` (nav order = display order, newest first)
3. Run `mise run serve` to verify

## Gotchas

- CI uses `requirements.txt` (`pip install -r requirements.txt`) to build and deploy the site to GitHub Pages. Always run `mise run export` after changing `pyproject.toml`.
- CI deploys on push to `main` or `master` — no manual deploy step.
- Nav in `mkdocs.yml` must list every year file or it won't appear on the site.
- In `docs/`, use `*` for list bullets instead of `-` to match existing content.
