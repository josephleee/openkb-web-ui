<!--
Security fixes: report the problem privately first (see SECURITY.md), not in a public pull request.
The title becomes the squash-merge commit subject, so use the commit style, e.g. "fix(chat): ...".
See CONTRIBUTING.md for setup and conventions.
-->

## What and why

<!-- What does this change, and why? Link the issue it closes, e.g. "Closes #12". -->

## How I tested it

<!-- Commands you ran and what you checked by hand. -->

## Checklist

- [ ] Backend lint passes: `cd backend && uv run --locked --only-group dev ruff check --output-format=github . ../scripts`
- [ ] Backend tests pass: `cd backend && uv sync --locked && uv run --locked pytest -q`
- [ ] Frontend checks pass, if `frontend/` changed: `cd frontend && npm run typecheck && npm test && npm run build`
- [ ] Tests added or updated for the behaviour this changes
- [ ] If `README.md` changed, `README.ko.md` and `README.zh-CN.md` say the same (or the PR says which translation is still needed)
- [ ] User-visible changes are listed under `Unreleased` in `CHANGELOG.md`
- [ ] No API keys, `.env` files or private knowledge base content included
