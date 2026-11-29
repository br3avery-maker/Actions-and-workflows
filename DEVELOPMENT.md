# Development, tests and target runtime

## Runtime and dependencies
Current documentation checker: Python standard library; existing CI uses Python 3.11 on ubuntu-latest ([workflow](.github/workflows/starter-readiness.yml)). Runtime and dependencies for future Action capabilities remain GAP-001.

## Build
No library build or packaged deliverable exists in the inspected tree. Documentation check: `python3 scripts/check_starter.py --mode template .` and `python3 scripts/check_starter.py --mode ready .`. At intake candidate `307f63d`, template mode reported 33 documented blanks and zero errors; ready mode failed on the unfilled starter documents ([run](https://github.com/br3avery-maker/Actions-and-workflows/actions/runs/46202880467)).

## Tests
`python3 -m unittest discover -s tests -p 'test_*.py' -v` tests the documentation checker. In the cited run the readiness failure stopped execution before this test step; no Action runtime tests have been run. Check the exact current PR head for subsequent results.

## Device and integration acceptance
Headless research and GitHub-hosted CI. Future library capabilities require independent consumer fixtures and target runner receipts; see GAP-001. No Android, browser, signing or deployment acceptance is claimed.

For applicable graphical interfaces, follow [UI.md](UI.md) and record actual target runtime and rendered evidence. For headless projects, record API/CLI and independent consumer acceptance instead. See [ARCHITECTURE.md](ARCHITECTURE.md), [REUSE.md](REUSE.md) and [SECURITY.md](SECURITY.md) for boundaries and dependencies.
