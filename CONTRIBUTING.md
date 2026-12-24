# Contributing to myneta

Yes, contributions are welcome.

This repo is one **family** of the s1d-labs scrape pool: scrapers for MyNeta / ADR data (planned-sources category **E**, political links and public officials). `CLAUDE.md` is the pool contract; `handoff/` has per-source notes; `CONSENT.md` records site permissions.

## How to contribute

1. **Fork** this repo (s1d-labs/myneta) to your account.
2. **Clone** your fork and create a branch:

   ```bash
   git clone https://github.com/<your-user>/myneta.git
   cd myneta
   git checkout -b <your-change>
   ```

3. **Make your change** — docs, a task script, a test, a parse fix, or a handoff note.
4. **Run the tests**:

   ```bash
   python -m venv .venv
   .venv/bin/pip install -r requirements.txt pytest
   .venv/bin/python -m pytest tests
   ```

5. **Commit** on your branch and **push** it to your fork.
6. **Open a pull request** against `s1d-labs/myneta:main`. Describe what changed and why.

## Repository layout

| File | Purpose |
|------|---------|
| `README.md` | What this family scrapes and how to run it |
| `CLAUDE.md` | Pool contract the runner and hub enforce |
| `CONSENT.md` | Site permissions (MyNeta needs ADR's) |
| `family.py` | Projects, targets, env, queue items, health checks |
| `scrape.json` | Setup steps and tasks |
| `setup_family.py` | Registers projects, pool entries, health checks, seeds queues |
| `*.py` (task scripts) | One per task named in `scrape.json` |
| `handoff/` | Per-source notes |
| `data/` | Committed plan outputs (elections, parties, ECI docs, wikidata positions) |
| `tests/` | pytest tests and synthetic/saved pages |
| `certs/` | Root CA certs used for verification |
| `.github/workflows/` | `setup`, `check`, `plan-myneta`, `plan-myneta-party` |

## Rules to follow

- Edit `family.py`, `scrape.json`, and the task scripts. Keep `parse()` pure and test it on saved pages.
- Never add secrets, tokens, or storage keys anywhere in this repo. Uploads go through `hub.upload_many`.
- After changing `family.py`, the owner runs the **setup** workflow (Actions → setup).
- Be polite to the site: report every request (`n_http`, `t_http_s`, `http_<code>`, `http_error`), obey `hub.settings`, back off on 403/429/503, exit when the queue is empty.
- Records keep what links people to parties, firms, contracts, posts and cases. Leave out voter-roll numbers, property addresses, bank lines, private lenders, income-tax figures, phone numbers, emails, home addresses, family details, and full dates of birth. Tests check these never reach a record.
- Writing uses ASD-STE100 Simplified Technical English (one meaning per word, short sentences, imperative mood, active voice).

## Personal data (DPDP Act)

See `README.md` → "Personal data (DPDP Act)". Do not commit personal data to `tests/pages/` (it holds personal data and is not committed). Use `tests/fetch_*_pages.py` to re-fetch test pages.

## Where to ask

Open an issue in `s1d-labs/myneta` for questions, or comment on an existing PR.
