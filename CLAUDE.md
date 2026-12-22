# BlueWatch

Finds new ocean companies in public registers and shows what is known and what is missing about each one (FastAPI and
React; README.md, ARCHITECTURE.md). Built for the JunctionX Turku 2026 challenge.

## Rules for agents

- This repo is public, and so are its branches, commits and pull requests. Keep client names, server details and
  internal links out of all of them.
- Never commit or push to main. Work on a branch named `<you>/<short-slug>`, one change per branch.
- Open the pull request as a draft. Mark it ready only when the person says the work is ready; never merge it.
- A change is done when you have run the tests below yourself and the pull request's `ci` checks are green
  after it was marked ready. On a draft only gitleaks runs and `tests` fails on purpose; the skipped checks show
  as passed but didn't run.
- Organisations, never people: no personal names, e-mail addresses or phone numbers in the data, the code, the tests
  or the logs (README, "Design rules"). No client data either. The register records in `data/` are public and there on purpose.
- Secrets come from the environment (`.env.local` is git-ignored), never from a committed file. If gitleaks flags
  something, remove it; don't silence it.

## Run the tests

The same commands as the `backend` and `frontend` jobs in `.github/workflows/ci.yml`, with Python 3.12 and Node 24.
They need no secrets, and the tests can't reach the network.
Use a recent Python 3.12: one outreach test fails on 3.12.3, the version Ubuntu 24.04 ships, and passes on 3.12.16.

```bash
python3.12 -m venv .venv && . .venv/bin/activate   # only locally: CI installs into its own Python
pip install -e ".[dev]"
ruff check .
ruff format --check .
pytest
cd frontend
npm ci
npm run check
npm run build
```

## Run it locally

README, "Run it": it runs offline on the recorded data in `data/`, without keys.
