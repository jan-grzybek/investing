# Security Policy

## Threat model

This repository builds a public web page from a *private* data source:

1. **Secrets** held by the production GitHub Actions workflow
   (`.github/workflows/main.yml`) -- the Google service-account JSON
   passed in as `GSHEET_CREDS` and the sheet identifier
   `GSHEET_ID`. Both come from repository secrets and are passed to a
   single step: the page build in the deploy workflow's `Update` job.
2. **Absolute portfolio values** read from that Google Sheet -- share
   counts, per-trade sizes, cash balances, dividend cash payouts, and
   above all the total portfolio value (net worth). None of these are
   intended to be published. The page exposes *derived percentages*
   (weights, returns, allocations) plus per-share transaction prices
   (market-observable, and disclosing nothing about position size on
   their own). The invariant: no published value, alone or combined
   with others, may reveal net worth -- or a share count / position
   value / cash balance from which it could be derived -- at any point
   in time.

Because the build runs in a public repository, **job logs are
world-readable** and act as a side channel for both classes of data.

## Mitigations in place

* `investing.safe_run._run_main_safely` wraps `main()` so that
  **both** `sys.stderr` / fd 2 **and** `sys.stdout` / fd 1 are fully
  redirected for the duration of the build. The stderr path silences
  output from C extensions that bypass the Python wrappers (NumPy /
  Pandas warnings, `gspread` HTTP error bodies, `yfinance`
  rate-limit notices, etc.). The stdout path defends against a
  transitive dependency emitting nominal values via `print()` (debug
  modes in `httpx`, `tqdm`-style progress lines, etc.) -- those land
  in a discarded in-memory buffer rather than the public job log.
* The curated `Build OK: ...` summary line routes through
  `investing.safe_run.emit_summary`, which writes to the stashed
  real stdout while the redaction is active. The line is composed
  exclusively of quantities the rendered page also publishes (TWR /
  CAGR percentages, holding counts) so the job log gets a positive
  build signal without surfacing privacy-sensitive values.
* On failure, the wrapper restores `stderr` and prints a
  *hand-formatted* traceback that is deliberately built from public
  identifiers only: exception class, per-frame `filename:lineno`,
  function name, source line. It drops `str(exc)`, exception
  `__notes__` and local variables -- the usual channels through
  which runtime values surface.
* All progress / diagnostic output in the pipeline goes through
  `investing.log.logger`; the package contains no `print()` calls in
  non-test code (other than the curated summary above). Do not
  reintroduce them.
* The repository's artifact and log retention is **3 days**
  (Settings -> Actions -> General), so whatever a leak put in a job log
  is public for days, not months. GitHub removes the whole run record
  with its logs, check results included: the Actions tab and
  `gh run list` show only the last three days, and a merged PR older
  than that shows "no checks" though they passed. For older deploy
  history read the `github-pages` deployments
  (`gh api repos/jan-grzybek/investing/deployments`), which are kept.
* `_gspread_client` accepts the service-account JSON inline via the
  `GSHEET_CREDS` environment variable so the secret never lands on
  the runner's filesystem.
* The deploy workflow scopes its token per job, not once for the whole
  workflow, and every job starts from an empty grant (beyond the
  `metadata: read` GitHub always includes). The build job (`Update`)
  opts in to `contents: read` and to `issues: write` for the
  maintenance notifier. The publish job (`Deploy`) opts in to `pages: write` and
  `id-token: write` and nothing else. So the token held by the job
  that runs the third-party dependency set alongside the sheet
  credentials cannot create a Pages deployment or mint an OIDC token,
  and the token held by the job that publishes cannot push to `main`
  or file issues.

  This narrows what each token can do; it does not isolate the build
  from the site. `Update` still produces the artifact that `Deploy`
  publishes unreviewed.
* `main` is guarded by the "main: require Tests" ruleset: a commit
  lands only once `lint` and `pytest (3.12 / 3.13 / 3.14)` have passed
  on it. The bots' own pushes (auto-populated `sector_overrides.toml`
  stubs, the monthly `market_data/` snapshot, the `logos/tight/`
  mirror) go through the `BOT_PUSH_KEY` deploy key, the ruleset's one
  bypass, since a personal repo cannot exempt GitHub Actions itself.
  The key is the larger power here -- write access to `main` that
  never expires -- so no job that runs third-party code ever receives
  it. Running the push in a later step of the build job would not be
  enough: steps of one job share the runner, its passwordless-sudo
  user, the checkout, `$GITHUB_PATH` and any process left running, so
  a compromised dependency could plant a git hook, shadow `git` or
  `ssh`, or wait for the key to appear. Instead the build job uploads
  the files it changed as an artifact, and a separate job on a fresh
  runner, one that installs and runs nothing from the dependency set,
  pushes them (`scripts/bot_push.sh`). It checks out the commit, takes
  only the expected paths from the artifact (`sector_overrides.toml`,
  `market_data/` on the monthly run, `logos/tight/`), and fails on
  any other path or any non-regular file before it reads the key.

  The artifact itself stays untrusted: a compromised build can still
  push arbitrary content to those data paths, past the ruleset. That
  is no more than it can already publish through the Pages artifact,
  but it lands on `main`, so review bot commits like any other change
  when a dependency is in doubt, and rotate the key if one is ever
  found compromised.
* `.github/workflows/security.yml` runs `pip-audit` against both
  lockfiles (OSV.dev advisory feed, `--strict` so known CVEs fail
  the build) and a CodeQL Python scan (`security-and-quality` query
  set) on every push, PR, and weekly cron sweep.

## Third-party scripts on the deployed page

The rendered page loads exactly one third-party asset: the Cloudflare
Web Analytics beacon
(`https://static.cloudflareinsights.com/beacon.min.js`). It is
allow-listed in the page's `script-src` Content-Security-Policy
directive (`investing/webpage/head.py`) and the matching `<script>`
tag is composed by `investing.webpage.head.build_analytics_tag`.
The embedded `data-cf-beacon` token is a write-only identifier
(grants push access to the analytics dashboard but reveals nothing
about the dataset on its own), so its presence in source is
intentional. Removing or swapping the provider means editing both
the CSP and the tag together; the matching `head.py` constants are
the single edit surface.

## Reporting a vulnerability

Please open a private security advisory via GitHub's "Security" tab
rather than a public issue or PR. If you believe a leak has already
occurred in published job logs or in the served page, include the
specific URL and the line range so we can rotate the affected secrets
and rewrite history if needed.

## When changing the build pipeline

If you touch `investing/safe_run.py`, the workflow files, or anything
that runs around `main()`, please verify:

* No new `print()` calls reaching `sys.stdout` directly (use
  `investing.log.logger` for diagnostics; route the curated build
  signal through `safe_run.emit_summary`). The leak-safe wrapper
  now redirects stdout too, but a future redaction that misses one
  of the streams would silently re-open the leak.
* No new redirections that swap stderr / stdout back to a tty path.
* No code paths that re-raise with the offending value embedded in
  the message (e.g. `raise ValueError(f"bad row: {row!r}")`). Use the
  `SheetParseError` pattern in `investing/sheets.py` instead -- it
  builds the message from row coordinates only.
* No `--no-redact` style escape hatch in CI; if a build fails and the
  sanitized summary isn't enough, reproduce locally with
  `python -m investing` instead.
