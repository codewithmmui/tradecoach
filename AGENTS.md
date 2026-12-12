# Agent guide

## Project
TradeCoach is an AI coach that detects behavioural trading mistakes from the user's own trade history and produces a weekly report with cited trades.

## Stack
- `frontend/`: Next.js (App Router), TypeScript, Tailwind CSS.
- `backend/`: FastAPI, Python 3.11, pandas, SQLite via SQLModel.
- Tests: pytest (backend), Vitest (frontend unit), Playwright (end-to-end).
- Deploy: Vercel (frontend), Render (backend).
- CI: GitHub Actions.

## Commands
- `make dev`: run the app locally.
- `make test`: run all tests.
- `make lint`: run linters.
- `make review`: show `git status` and a diff summary.

## Agent rules
- Make small commits with conventional prefixes (`feat:`, `fix:`, `docs:`, `test:`, `chore:`, `refactor:`, `ci:`).
- Every detector is a pure function with unit tests and a fixture in `backend/tests/fixtures/`.
- Every insight cites the trade IDs it is based on.
- At the end of each stage, update `README.md` and `docs/EVIDENCE.md`.
- Run `make test` before declaring work done.

## Data
- Real Zerodha and Delta exports live only in `data/raw/`, which git ignores. Never commit or copy them elsewhere.
- Test fixtures live in `backend/tests/fixtures/`. They must be anonymised and hand-checked: no account IDs, client codes, order IDs or real names. See `backend/tests/fixtures/README.md`.
- Never commit `.env` files or API keys. The repository is public.

## Commits
- Run `git status` and review the file list before every commit.
