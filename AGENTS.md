# star-mind

Personal Markdown knowledge base + web reader/editor. Single Python file, stdlib only.

## Run

- Server: `python3 reader.py` (default port 8000, dir = repo root). Options: `--port N`, `--dir /path`.
- Verify: `./verif.sh` (or `./verif.sh --port 8909`). Starts its own server, runs 10 checks, kills it on exit. Requires `curl` + `python3`.
- Never run two servers on the same port; `verif.sh` uses 8909 to avoid clashing with a dev server on 8000.

## Architecture

- `reader.py` — HTTP server (ThreadingHTTPServer) + Markdown renderer + API. `BASE` is a module global reassigned in `main()` from `--dir`; all path resolution goes through it.
- `cuisine/` — frontend assets served at `/cuisine/` (`app.js`, `app.css`, `vendor/marked.min.js`). HTML shell is the `PAGE` string in `reader.py`.
- Notes are `*.md` scanned recursively under `BASE`. Folders become the sidebar tree.

## API (all JSON)

- `GET /api/files` — list notes with path/title/tags/excerpt.
- `GET /api/doc?path=` — server-rendered HTML + TOC.
- `GET /api/raw?path=` — raw markdown.
- `POST /api/save?path=` — body = markdown; creates `.bak` before overwrite.
- `GET /api/graph` — `{nodes:[{id,title}], edges:[{from,to}]}` from `[[wikilinks]]`.

## Conventions / gotchas

- Frontmatter is minimal YAML parsed by regex: `tags: [a, b]` or `tags: a b`. Keep new fields one-line and simple.
- Wikilinks `[[target]]` (and `[[target|alias]]`) resolve by stem / title / path (case-insensitive). Prefix `!` marks embeds and is skipped in graph.
- Two renderers exist: server `md_to_html` and client `marked.min.js`. Keep them roughly in sync.
- Frontend assets are cache-busted via `?v=6` query strings in `PAGE`; bump the version when editing `app.js`/`app.css`.
- `list_md` skips any file whose name contains "reader"; `build_graph` skips `.bak`.
- Save guardrails: path must end in `.md`, no `..` segments, stay under `BASE`, max 1 MB, UTF-8. Reuse these for any new write endpoint.
- `.gitignore` ignores `*.bak`, `__pycache__`, `*.pyc`, `*.tmp`, `.save-*`.

## No tests beyond verif.sh

There is no test framework. `verif.sh` is the only automated check; run it after changes to `reader.py` or `cuisine/`.