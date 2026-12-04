# OpenKB Web UI

**English** | [한국어](README.ko.md) | [简体中文](README.zh-CN.md)

A self-hostable web interface for [**OpenKB**](https://github.com/VectifyAI/OpenKB) —
the open-source tool that compiles your documents into an LLM-maintained,
wiki-style knowledge base.

![Dashboard: mini knowledge graph, KB counts, wiki health, recent activity, and the light/dark theme toggle](docs/assets/dashboard.gif)

OpenKB is CLI-only: it has no REST API and no web UI. This project wraps one
OpenKB knowledge base with a **FastAPI** backend and a **React** frontend so you
can browse the wiki, chat over it, manage documents, and explore the knowledge
graph from your browser.

> Unofficial companion project. Not affiliated with VectifyAI. MIT licensed.

---

## Features

| Section | What it does |
| --- | --- |
| **Dashboard** | A mini knowledge graph, KB status (documents / concepts / entities / last compile), an ask box that opens a new chat, an activity feed parsed from `wiki/log.md`, and structural health checks (broken links, orphans, index sync, invalid frontmatter). |
| **Wiki** | Browse every compiled page grouped by kind. Markdown renders with `[[wikilinks]]` turned into navigation — resolved links are clickable, unresolved ones show as muted text — and page images served inline. |
| **Chat** | Streaming, multi-turn chat over the wiki with a per-answer provenance trail of the tool calls the agent made. Sessions are persisted by OpenKB itself, so they're shared with `openkb chat`. Includes a one-shot query endpoint. |
| **Documents** | List documents, upload files or add URLs, remove (with a dry-run plan you confirm), and recompile — all with live job progress streamed over SSE. |
| **Graph** | Interactive force-directed knowledge graph built from OpenKB's own `build_graph()`, colored by node type, with node search and type filters. Click a node to open its page. |

Light and dark themes are built in.

## Tour

Every clip below was recorded from the real UI running on the demo knowledge
base (see [Try it without a knowledge base](#try-it-without-a-knowledge-base)).

### Wiki

Pick a page from the tree, then follow `[[wikilinks]]` from page to page.

![Wiki: opening a concept page and following wikilinks to related pages](docs/assets/wiki.gif)

### Chat

Reopen a saved session and jump from a cited page straight into the wiki. The
clip shows the session that ships with the demo KB; asking new questions needs
an LLM key.

![Chat: opening a saved session and following a cited page into the wiki](docs/assets/chat.gif)

### Documents

Removing a document shows a dry-run plan first; once you confirm, the job log
streams in live.

![Documents: reviewing the removal plan for a document and watching the job log](docs/assets/documents.gif)

### Graph

Search for a node, filter by type, and click a node to open its page.

![Graph: searching nodes, toggling a type filter, and clicking a node to open its page](docs/assets/graph.gif)

## Architecture

The wrapper follows a split dictated by how OpenKB is built:

- **Reads and chat run in-process** against the `openkb` Python package. There is
  no JSON output mode in the CLI, so the backend imports OpenKB directly
  (`build_graph`, `frontmatter`, `chat_session`, `lint`, …). Chat and query
  bypass the CLI's terminal-coupled `run_chat`/`run_query` and consume
  `agents.Runner.run_streamed(...)` directly, mapping events to Server-Sent
  Events.
- **Mutations run as `openkb` CLI subprocesses** through a single-worker job
  queue. `add_single_file` calls `asyncio.run()` internally, `_setup_llm_key`
  mutates process-global state, and OpenKB's advisory file lock + crash-recovery
  journal are designed around process boundaries — so add / remove / recompile
  are shelled out one at a time per KB, with stdout parsed into progress events.
  Outcomes are classified by `[OK]`/`[ERROR]`/`[SKIP]` output markers because
  the CLI's exit codes are unreliable.

One server process serves exactly one knowledge base and one credential context.

```
openkb-web-ui/
├── backend/        FastAPI app (Python ≥3.11, uv-managed) wrapping the openkb package
├── frontend/       Vite + React 18 + TypeScript + Tailwind
├── scripts/        make_demo_kb.py — build a synthetic KB with no LLM calls
└── docs/           design spec, README assets
```

## Quick start

**Prerequisites:** Python ≥ 3.11 and an existing OpenKB knowledge base
(`pip install openkb` then `openkb init`). Chat, query, and document ingestion
need an `LLM_API_KEY` configured for the KB (in `<kb>/.env` or
`~/.config/openkb/.env`) exactly as the OpenKB CLI expects; browsing, the graph,
and status work without one.

### Install from PyPI (from the first release)

From its first PyPI release on, the whole app (the backend plus the built
frontend) ships as one Python package, `openkb-web`, so you need neither Node.js
nor a source checkout:

```bash
uvx openkb-web --kb-dir /path/to/your/kb        # run it without installing (uv)
pipx run openkb-web --kb-dir /path/to/your/kb   # same, with pipx

# or install it
pip install openkb-web
openkb-web --kb-dir /path/to/your/kb            # then open http://127.0.0.1:8000
```

Until that release is out, or to work on the code, run it from source as below.

### From source: production-style (backend serves the built frontend)

These need [`uv`](https://docs.astral.sh/uv/) and Node.js 20.x (20.19+), 22.x (22.12+), or 24+.

```bash
# 1. Build the frontend
cd frontend
npm install
npm run build

# 2. Run the backend — it serves ../frontend/dist automatically
cd ../backend
uv sync
uv run openkb-web --kb-dir /path/to/your/kb   # then open http://127.0.0.1:8000
```

### From source: development (Vite dev server + hot reload)

```bash
# Terminal 1 — backend API on :8000
cd backend && uv sync && uv run openkb-web --kb-dir /path/to/your/kb --reload

# Terminal 2 — frontend on :5173, proxying /api to :8000
cd frontend && npm install && npm run dev
```

### Try it without a knowledge base

`make_demo_kb.py` builds a realistic synthetic KB entirely from local files (no
LLM calls), so you can explore every read-only screen immediately:

```bash
# 1. Build the frontend (skip if you already did)
cd frontend && npm install && npm run build

# 2. Create the demo KB and serve it
cd ../backend && uv sync
uv run python ../scripts/make_demo_kb.py /tmp/demo-kb
uv run openkb-web --kb-dir /tmp/demo-kb   # then open http://127.0.0.1:8000
```

## Configuration

| Variable | Purpose |
| --- | --- |
| `--kb-dir` / `OPENKB_WEB_KB_DIR` | Knowledge base directory (must contain `.openkb/`). Explicit only — no walk-up discovery. |
| `--host`, `--port` | Bind address (default `127.0.0.1:8000`). Any `--host` other than a loopback address (`127.0.0.0/8`, `::1`, `localhost`), including `0.0.0.0` and `::`, is refused unless an access token is set. |
| `OPENKB_WEB_TOKEN` | Optional access token, off by default. When set, every API request needs it: the browser shows a sign-in screen and then keeps an HttpOnly session cookie; API clients send `Authorization: Bearer <token>`. At least 16 printable ASCII characters, no spaces. |
| `--token-file` / `OPENKB_WEB_TOKEN_FILE` | Read the access token from a file instead, which keeps it out of your shell history and the server's environment. There is deliberately no option that takes the token itself (it would show in the process list). |
| `OPENKB_WEB_CORS_ORIGINS` | Comma-separated allowed origins for the dev frontend (default `http://localhost:5173,http://127.0.0.1:5173`). |
| `OPENKB_WEB_ALLOWED_HOSTS` | Comma-separated extra `Host` names to serve, on top of `localhost`, `127.0.0.1` and `[::1]` (any port) — set it when you deliberately serve the UI under a LAN name or behind a reverse proxy (e.g. `kb.lan,*.example.com`). Requests with any other `Host` get 400 (DNS-rebinding guard); `*` turns the check off. |

The model, language, and LLM credentials come from the KB's own
`.openkb/config.yaml` and `.env` — this UI does not manage them.

## Security model

This is a **local, single-user tool**. By default it has no authentication, same
as the OpenKB CLI: it binds to `127.0.0.1` and only answers to allowlisted
`Host` names (see `OPENKB_WEB_ALLOWED_HOSTS`), so a DNS-rebinding page cannot
reach it through your browser. Because a local server is still reachable from a
browser, state-changing requests are protected by an Origin/same-origin CSRF
guard, path parameters are traversal-checked, and document/URL arguments passed
to the CLI are validated.

An **optional access token** protects the whole API when others can reach the
port. It is required for any non-loopback `--host`:

```bash
python3 -c 'import secrets; print(secrets.token_urlsafe(32))' > ~/.openkb-web-token
chmod 600 ~/.openkb-web-token
openkb-web --kb-dir /path/to/kb --token-file ~/.openkb-web-token
```

The token is a single shared secret, not user accounts, and the server speaks
plain HTTP, so the token is not protected in transit. For access from another
machine, keep the default bind and use an SSH tunnel
(`ssh -L 8000:127.0.0.1:8000 <host>`) or a TLS-terminating reverse proxy, with a
token whenever anyone else can reach the port.

See [SECURITY.md](SECURITY.md) for the full security model, known limitations,
safe-deployment notes, and how to report a vulnerability privately. Please do
not report security problems in public issues.

## Development

```bash
# Backend lint and tests (synthetic KB fixture, no LLM, no network)
cd backend && uv run ruff check . ../scripts && uv run pytest -q

# Frontend checks
cd frontend && npx tsc --noEmit && npm run build && npx vitest run

# Python package (sdist + wheel in backend/dist, with the frontend inside)
cd frontend && npm ci && npm run build && cd ../backend && uv build
```

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs these checks on every pull
request and every push to `main`, the backend on Python 3.11, 3.12 and 3.13.

`uv build` embeds `frontend/dist` in the package and fails if the frontend has
not been built. Publishing is automated: when a GitHub release is published,
[`.github/workflows/release.yml`](.github/workflows/release.yml) builds both
files and uploads them to PyPI with trusted publishing.

To contribute, see [CONTRIBUTING.md](CONTRIBUTING.md): development setup,
checks to run before a pull request, and the commit and pull request
conventions. Notable changes are listed in [CHANGELOG.md](CHANGELOG.md).

## Compatibility

Pinned to `openkb==0.4.3`. The in-process reads depend on some of OpenKB's
internal helpers (e.g. `lint._WIKILINK_RE`), so the version pin matters — expect
to revisit it when OpenKB changes its layout.

## Non-goals (v1)

Multi-KB switching in one server, user accounts and login providers (only an
optional shared access token is supported), the skill/deck generators,
LLM-based semantic lint, and Docker packaging are intentionally out of scope for
now.

## License

MIT — see [LICENSE](LICENSE).
