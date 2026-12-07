# Contributing to OpenKB Web UI

Thanks for helping out. This guide covers how to set up the project, how to
check your change before you open a pull request, and the conventions the
project follows.

By taking part you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

> [!IMPORTANT]
> **Never report a security problem in a public issue, pull request or
> discussion.** Report it privately as described in [SECURITY.md](SECURITY.md),
> using GitHub's private vulnerability reporting form:
> <https://github.com/josephleee/openkb-web-ui/security/advisories/new>.

## Before you start

- **Bugs and feature ideas:** open an issue with the bug report or feature
  request form. For a change that is more than a small fix, open an issue first
  so we can agree on the approach before you write the code.
- **Check the scope.** The README lists the [non-goals for
  v1](README.md#non-goals-v1). Ingestion, compilation and the chat agent are
  implemented by [OpenKB](https://github.com/VectifyAI/OpenKB) itself; problems
  in those belong in [OpenKB's issue
  tracker](https://github.com/VectifyAI/OpenKB/issues).
- This is a one-maintainer project. Reviews happen on a best-effort basis.

## Development setup

You need:

- Python 3.11, 3.12 or 3.13 and [`uv`](https://docs.astral.sh/uv/) for the backend
- Node.js 20.x (20.19+), 22.x (22.12+), or 24+ and npm for the frontend (CI uses Node.js 24)

The commands below are run from the repository root unless a `cd` says
otherwise.

### Backend

```bash
cd backend
uv sync --locked
```

`uv sync --locked` creates `backend/.venv` with the runtime and dev dependencies
(pytest, pytest-asyncio, httpx and Ruff) from `uv.lock`. It is an editable install, so
it works without a built frontend.

### Frontend

```bash
cd frontend
npm ci
```

`npm ci` installs exactly what `package-lock.json` pins.

### A knowledge base to develop against

`scripts/make_demo_kb.py` builds a synthetic knowledge base from local files,
with no LLM calls. `demo-kb/` at the repository root is in `.gitignore` for
this purpose:

```bash
cd backend
uv run python ../scripts/make_demo_kb.py ../demo-kb
```

Every read-only screen works on the demo KB. Chat, query and document
ingestion need an `LLM_API_KEY` configured for the KB (in `<kb>/.env` or
`~/.config/openkb/.env`), exactly as the OpenKB CLI expects. Never commit a key.

### Run the app with hot reload

```bash
# Terminal 1: backend API on http://127.0.0.1:8000, restarts on Python changes
cd backend
uv run openkb-web --kb-dir ../demo-kb --reload

# Terminal 2: Vite dev server on http://localhost:5173, proxying /api to :8000
cd frontend
npm run dev
```

Open <http://localhost:5173>. To try the production-style setup instead, run
`npm run build` in `frontend/`; the backend then serves `frontend/dist` itself
on <http://127.0.0.1:8000>.

## Check your change

The [CI workflow](.github/workflows/ci.yml) runs on every pull request and
every push to `main`. Run the following checks locally before opening a PR.

### Backend lint and tests

Ruff checks the backend and the shared scripts. CI runs the test commands
below for each of Python 3.11, 3.12 and 3.13.

```bash
cd backend
uv run --locked --only-group dev ruff check --output-format=github . ../scripts
uv sync --locked
uv run --locked pytest -q
```

The suite uses a synthetic KB fixture and needs no LLM key and no network.
At interpreter exit pytest may print a `PytestUnraisableExceptionWarning`
("Event loop is closed") and a `swigvarlink` deprecation warning. Both appear
on `main` too; what counts is the `passed` line.

### Frontend type check, tests and build

```bash
cd frontend
npm ci
npm run typecheck   # tsc --noEmit
npm test            # vitest run
npm run build       # tsc --noEmit, then vite build into frontend/dist
```

CI runs these three checks in separate jobs, each starting with `npm ci`.
The TypeScript type check serves as frontend lint. Match the style of the
code around your change.

### Python package

The package job downloads `frontend/dist` from the frontend build job. To
build the sdist and wheel locally, first run the frontend build above, then
run these commands from the repository root with Python 3.13:

```bash
cd backend
uv build
uvx twine==7.0.0 check --strict dist/*
```

`uv build` creates the sdist and builds the wheel from it. CI checks that
both contain `openkb_web/static/index.html`, that the wheel contains JavaScript
assets, and that its HTML matches the frontend build byte for byte. It then
checks both distributions with Twine, installs the wheel with the locked
runtime dependencies, and verifies from outside the checkout that the server
finds the bundled HTML and JavaScript in `site-packages`. The
[package job](.github/workflows/ci.yml) contains the full verification commands.

## Making changes

- **Tests.** Behaviour changes and bug fixes come with tests. Backend tests
  live in `backend/tests/` and use the synthetic KB from
  `backend/tests/conftest.py`. Frontend tests sit next to the code they cover
  as `*.test.ts` / `*.test.tsx` (Vitest and Testing Library).
- **READMEs come in three languages.** If you change `README.md`, make the same
  change in `README.ko.md` (Korean) and `README.zh-CN.md` (Simplified Chinese):
  the same sections and facts, and identical code blocks. If you can't write
  one of the languages, say so in the pull request so the translation is done
  before it merges. `backend/README.md` is the package page shown on PyPI, so
  it uses absolute GitHub URLs for images and links.
- **Changelog.** Add user-visible changes under `## [Unreleased]` in
  [CHANGELOG.md](CHANGELOG.md).
- **Dependencies.** Commit the updated `backend/uv.lock` or
  `frontend/package-lock.json` with any dependency change. `openkb` is pinned
  to an exact version because the backend uses some of its internal helpers,
  so bump it in a pull request of its own.
- **Versions.** Don't change the version numbers. They are bumped when a
  release is cut (see the checklist at the top of
  `.github/workflows/release.yml`).

## Branches and pull requests

- Never commit to `main` directly. Every change goes through a pull request
  against `main`.
- Fork the repository and create a branch off the latest `main` with a short,
  descriptive name, such as `fix-upload-dropzone`.
- Keep a pull request to one topic. Unrelated fixes go in separate pull
  requests.
- Pull requests are squash-merged, and the pull request title becomes the
  commit subject on `main` (GitHub appends the PR number, for example
  `docs: add SECURITY.md (#3)`). Write the title in the commit style below.
- In the description, say what changed and why, how you tested it, and any
  behaviour change users will notice. The pull request template has a short
  checklist.

## Commit style

The history follows [Conventional Commits](https://www.conventionalcommits.org/):

```text
type(scope): short summary in the imperative, lowercase, no final period
```

- **Types** used so far: `feat`, `fix`, `docs`, `build` and `ci`.
- **Scope** is optional and names the area: `security`, `documents`, `chat`,
  `graph`, `dashboard`, `ui`. Leave it out when a change spans the whole
  project.
- **Body:** explain what was wrong and why the change fixes it, then what
  changed. Call out behaviour changes. Wrap lines at about 72 characters.

Examples from the history:

```text
fix(security): bound document page ranges and validate Host header
feat(dashboard): graph-first redesign — mini knowledge graph hero
fix(ui): contain upload dropzone in its card; add GitHub link in sidebar footer
build: ship the frontend inside the wheel and prepare PyPI publishing
docs: add SECURITY.md
```

## Security reports

Do not open a public issue, pull request or discussion for a security problem,
and do not send a fix as a public pull request before the problem has been
reported. Follow [SECURITY.md](SECURITY.md): report it through GitHub's private
vulnerability reporting (the repository's **Security** tab, then **Report a
vulnerability**). Vulnerabilities in OpenKB itself go to that project, as
SECURITY.md explains.

## License

By contributing, you agree that your contributions are licensed under the
[MIT License](LICENSE) that covers this project.
