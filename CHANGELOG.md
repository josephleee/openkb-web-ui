# Changelog

All notable changes to OpenKB Web UI are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versions match the `openkb-web` package version in `backend/pyproject.toml`, and
releases are tagged `v<version>`.

## [Unreleased]

## [0.1.1] - 2026-12-24

### Added

- The `openkb-web` Python package bundles the backend and built frontend.
  Run the app with `uvx openkb-web` or `pipx run openkb-web`, or install it
  with `pip install openkb-web`. No Node.js or source checkout is required. ([#4])
- A release workflow (`.github/workflows/release.yml`) that builds the sdist
  and wheel and publishes them to PyPI with trusted publishing when a GitHub
  release is published. ([#4])
- CI runs Ruff, pytest on Python 3.11–3.13, TypeScript checks, Vitest, a
  frontend build and package checks on pull requests and pushes to `main`.
  Dependabot checks uv, npm and GitHub Actions dependencies weekly. ([#17])
- Contributor documentation: `CONTRIBUTING.md`, a code of conduct (Contributor
  Covenant 2.1), issue forms for bug reports and feature requests, a pull
  request template, and this changelog. ([#16])

### Changed

- The Python distribution is renamed from `openkb-web-backend` to `openkb-web`.
  The import package (`openkb_web`) and the `openkb-web` command are
  unchanged. ([#4])
- The server serves the frontend bundled inside the installed package first,
  then `frontend/dist` from a source checkout. With neither, it serves the API
  only, as before, and now logs a warning. ([#4])
- Building an sdist or wheel now fails when the frontend has not been built
  (`cd frontend && npm ci && npm run build`), so a package without the UI is
  never produced. As a result,
  `pip install "git+https://github.com/josephleee/openkb-web-ui#subdirectory=backend"`
  no longer installs; use a release from PyPI or run from source. Editable
  installs (`uv sync`, `pip install -e`) are unaffected. ([#4])
- `pageindex==0.3.0.dev1`, the pre-release that `openkb==0.4.3` pins, is now a
  direct dependency, so a plain `uvx openkb-web` can resolve it. ([#4])

### Security

- `openkb-web` now requires a shared access token to bind to a non-loopback
  address. On loopback, authentication remains optional. Set the token with
  `OPENKB_WEB_TOKEN`, `--token-file` or `OPENKB_WEB_TOKEN_FILE`. The browser
  uses a session cookie after sign-in, and API clients can use a bearer
  token. ([#5])

## [0.1.0] - 2026-11-26

First tagged release. There is no PyPI package for this version; install it
from source as described in the README.

### Added

- FastAPI backend wrapping one OpenKB knowledge base (pinned to
  `openkb==0.4.3`) and a React frontend. Reads and chat run in-process against
  the `openkb` package; add, remove and recompile run as `openkb` CLI
  subprocesses through a single-worker job queue.
- Dashboard with a mini knowledge graph, knowledge base counts, an ask box
  that opens a new chat, an activity feed from `wiki/log.md`, and structural
  health checks (broken links, orphans, index sync, invalid frontmatter).
- Wiki browser that turns `[[wikilinks]]` into navigation and serves page
  images inline.
- Streaming, multi-turn chat over the wiki with a provenance trail of the
  agent's tool calls. Sessions are stored by OpenKB and shared with
  `openkb chat`. Includes a one-shot query endpoint.
- Document management: list, upload, add by URL, remove (with a dry-run plan
  to confirm) and recompile, with live job progress over Server-Sent Events.
- Interactive force-directed knowledge graph with node search and type
  filters.
- Light and dark themes.
- `scripts/make_demo_kb.py`, which builds a synthetic knowledge base with no
  LLM calls.
- README in English, Korean and Simplified Chinese, with feature GIFs. ([#1])
- `SECURITY.md` with the security model, known limitations, safe-deployment
  notes, and private vulnerability reporting. ([#3])

### Security

- Page ranges on `GET /api/documents/{doc}/source?pages=` are parsed without
  expanding them and capped at 100 pages per request. A single request with a
  huge range could previously exhaust the server's memory. Ranges past the end
  of a document now return 400 instead of an empty list. ([#2])
- Requests are served only when the `Host` header is `localhost`, `127.0.0.1`
  or `[::1]`, which closes a DNS-rebinding route to the local server. Add other
  names (a LAN name, a reverse proxy) with the new `OPENKB_WEB_ALLOWED_HOSTS`
  variable, or those requests get 400. ([#2])
- The chat agent's page tool is bounded by a temporary runtime guard around
  OpenKB's `parse_pages`. ([#2])

[Unreleased]: https://github.com/josephleee/openkb-web-ui/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/josephleee/openkb-web-ui/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/josephleee/openkb-web-ui/releases/tag/v0.1.0
[#1]: https://github.com/josephleee/openkb-web-ui/pull/1
[#2]: https://github.com/josephleee/openkb-web-ui/pull/2
[#3]: https://github.com/josephleee/openkb-web-ui/pull/3
[#4]: https://github.com/josephleee/openkb-web-ui/pull/4
[#5]: https://github.com/josephleee/openkb-web-ui/pull/5
[#16]: https://github.com/josephleee/openkb-web-ui/pull/16
[#17]: https://github.com/josephleee/openkb-web-ui/pull/17
