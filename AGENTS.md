# Agent guide

## Data
- Real Zerodha and Delta exports live only in `data/raw/`, which git ignores. Never commit or copy them elsewhere.
- Test fixtures live in `backend/tests/fixtures/`. They must be anonymised and hand-checked: no account IDs, client codes, order IDs or real names. See `backend/tests/fixtures/README.md`.
- Never commit `.env` files or API keys. The repository is public.

## Commits
- Run `git status` and review the file list before every commit.

## Commands
- `make dev`, `make test`, `make lint`, `make review` (`review` shows `git status` and a diff summary).
