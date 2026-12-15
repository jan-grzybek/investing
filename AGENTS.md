# AI agent instructions

This repository is a **personal project** maintained solely by Jan Grzybek for his own investment portfolio website. The repo is public on GitHub but is **not** intended for forks, pull requests, or use by other people.

When working here, do **not**:

- Add onboarding docs, contributor guides, Makefile shortcuts, or other tooling aimed at hypothetical external developers
- Assume the repo will be forked or that anyone else will contribute
- Add fork checklists, generic README development sections, or open-source boilerplate for strangers
- Optimize for outsiders discovering the project on GitHub

Treat all changes as for a single maintainer who already knows the repo. Prefer minimal, direct changes over ecosystem polish for external audiences.

## Python environment

Dev dependencies live in **`.venv/`** (`pip install -e '.[dev]'`). The venv is gitignored; bare `python` / `pytest` / `ruff` on PATH use system Python and will hit `ModuleNotFoundError`.

**Shell commands from the agent do not auto-activate the venv** — only the IDE's integrated terminal does (via `.vscode/settings.json`). Always prefix with `.venv/bin/`:

- `.venv/bin/python -m pytest …`
- `.venv/bin/python -m investing`
- `.venv/bin/ruff check .` / `.venv/bin/mypy investing scripts/preview.py`

If `.venv/` is missing: `python3 -m venv .venv && .venv/bin/pip install -e '.[dev]'`. Do not install project deps into system Python.

## CI parity hooks

Cursor runs [`.cursor/hooks/post-edit-verify.sh`](.cursor/hooks/post-edit-verify.sh) after each agent file edit and [`.cursor/hooks/post-agent-verify.sh`](.cursor/hooks/post-agent-verify.sh) when a session completes. Both mirror the **Tests** workflow (`ruff`, `mypy`, `scripts/build_assets.py --check`, full `pytest` with coverage). If a hook reports failures, fix them before pushing — the same gates run on GitHub (`test.yml`).

## Coverage is a one-way ratchet

**The floor is 100%** — every line and branch in `investing`. `fail_under` in
`pyproject.toml` enforces it on every Python version CI runs. Never lower it to
turn a red build green — if a change drops coverage, the missing tests are part
of that change, not a follow-up.

There is no headroom: a single untested branch fails CI, which is the point.
Do not reach for `# pragma: no cover` or coverage excludes; the rule below on
unreachable code is the only way out.

New code arrives with its branches covered. "Covered" means a test that would
fail if the branch were wrong, not one that merely executes it: write the test
so it pins the behaviour the branch exists for.

When a branch turns out to be unreachable, delete it rather than contorting a
test to reach it. Several already were — a `SafeHtml.__radd__` arm that
Python's binary-op protocol can never dispatch to, a year-tick `break` whose
guard is false by construction, an `if cached is None` inside a block that only
runs when it isn't, and seven one-line delegators kept "for any external caller"
that nothing called, and a zero-size check on images Pillow refuses to open.
Unreachable code is a finding, not a coverage problem. A defensive guard that
is reachable by calling the function directly with bad input is not
unreachable: test it that way.

## Secrets and private data

Pay **special attention** to not leaking secrets or private portfolio data — especially **raw spreadsheet source data**. The public site shows derived percentages (plus per-share transaction prices, see below); **absolute nominal values** from the Google Sheet — anything that reveals net worth at a point in time — must never appear in the repo, logs, tests, or agent output.

The build runs in a **public** repository, so **GitHub Actions job logs are world-readable** and act as a side channel for both secrets and nominal sheet values. See [SECURITY.md](SECURITY.md) for the full threat model, mitigations in [`investing/safe_run.py`](investing/safe_run.py), and third-party script policy.

**Credentials and identifiers** — never commit, echo in logs, paste into comments, or print in error messages:

- `GSHEET_CREDS` (service-account JSON)
- `GSHEET_ID` (spreadsheet identifier)
- Any other tokens, API keys, or workflow secrets

**Spreadsheet source data** — treat as confidential even when credentials are not involved:

- Share counts and per-trade *sizes*, cash balances, and total portfolio value (net worth)
- Dividend cash payouts and other absolute nominal amounts used to derive published percentages
- Raw sheet rows, cell values, or dumps of ingested data

The privacy line is **net worth**: nothing may disclose an absolute portfolio value — or a share count / position value / cash balance from which one could be derived — at any point in time. Per-share transaction *prices* are intentionally published in the Trades section: they are market-observable and reveal nothing about position size on their own (size is shown only as relative percentages). Publishing a per-share price is therefore **not** a leak; publishing a quantity, a cash amount, or any absolute USD figure is.

**Safe practices:**

- Use [`scripts/preview.py`](scripts/preview.py) with **synthetic** fixtures for local HTML/visual checks — not the live sheet.
- Keep test fixtures fictional; do not copy real holdings or trades into committed files.
- Avoid `print()` / logging that could surface runtime values from the pipeline; follow existing redaction patterns in [`investing/safe_run.py`](investing/safe_run.py).
- Before committing, scan diffs for sheet IDs, credential-shaped JSON, and numeric portfolio data that looks like production values.
- Do not suggest committing `preview/`, CI smoke output, or debug artifacts that were built from real data.

**When touching the build pipeline** (`investing/safe_run.py`, workflow files, or code around `main()`):

- Use [`investing.log`](investing/log.py) for diagnostics; route the curated build signal through `safe_run.emit_summary` only.
- Do not re-raise with runtime values in the message (e.g. `raise ValueError(f"bad row: {row!r}")`). Follow the `SheetParseError` pattern in [`investing/sheets.py`](investing/sheets.py) — coordinates only, never cell contents.
- Do not add `--no-redact` escape hatches for CI; reproduce failures locally with `.venv/bin/python -m investing`.

## Every observed issue becomes a GitHub issue

Anything wrong or missing that you notice here — a bug, a missing feature, a
stale or vulnerable dependency, a flaky test, doc drift, dead code, a weak
gate — is filed as an issue on `jan-grzybek/investing`, **whether or not it
belongs to the task at hand**. Do not silently fix out-of-scope things, and do
not leave them as a remark in chat or a `TODO` comment: either fix it inside
the current change, or file it. Noticed while working in another repo? File it
here all the same.

**This repo is public, so issues are world-readable.** The rules in
"Secrets and private data" above apply to every title, body and comment: no
sheet IDs, no credentials, no share counts, cash or absolute USD figures, no
raw sheet rows or values copied from a real build. Describe with synthetic
numbers or with coordinates only. A finding that is itself a leak or a security
hole is **not** a public issue — open a draft private advisory instead (the repo's
Security tab, or `gh api -X POST repos/jan-grzybek/investing/security-advisories`;
see [SECURITY.md](SECURITY.md)) and tell the owner in chat.

How to file:

1. `gh` defaults to the work account. Run `gh auth status`, and if the active
   account is not `jan-grzybek`, `gh auth switch -u jan-grzybek`, immediately
   before each write — it reverts on its own.
2. Search first: `gh issue list -R jan-grzybek/investing -s all -S "<words>"`.
   An open match gets a comment with the new evidence instead of a duplicate. A
   match closed as not planned stays closed unless the new evidence changes the
   case — then comment there and say why.
3. `gh issue create -R jan-grzybek/investing` with a title that states the
   defect or the gap (not the fix), and a body holding: what was observed;
   where (`path:line` at the commit SHA); how to reproduce it or the evidence;
   the impact on the published site or the build; a suggested fix, if known;
   and what work it was found during.
4. Triage with labels — exactly one type, one priority, at least one area:
   - **type:** `bug` · `enhancement` · `documentation` · `dependencies` ·
     `chore` (refactor, cleanup, test gaps, tooling; no behaviour change)
   - **priority:**
     `P1` — the published page shows something wrong or is broken, the deploy
     or CI on `main` is red, or a privacy guard is weakened;
     `P2` — a real defect or gap with contained impact (an edge-case holding,
     a degraded fallback, a weaker-than-intended check);
     `P3` — polish, cleanup, nice-to-have.
   - **area:** `area:pipeline` (sheet ingest, holdings, trades, performance,
     fx, market data) · `area:webpage` (rendering, assets, CSP, page a11y) ·
     `area:build` (CI, deploy, pre-commit, asset build, lockfiles, tooling)
   - add `needs-decision` when the fix depends on a choice of behaviour that is
     the owner's to make.
5. List the issues you filed, with their URLs, in your final reply.

`maintenance`, `sector`, `logo`, `invalid-override` and `ticker:*` belong to
the build's maintenance notifier (see CONTRIBUTING.md), which dedupes on them.
Do not hand-file issues with that label set; a missing sector or logo is the
notifier's to report.

Internal workflow notes: [CONTRIBUTING.md](CONTRIBUTING.md). Security policy: [SECURITY.md](SECURITY.md).
