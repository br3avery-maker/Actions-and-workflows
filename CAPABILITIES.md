# Capability and API inventory

Every capability must map to real exported code, a dependent app or consumer, tests, and an evidence level. If the repository is currently empty, state this in PROJECT.md and record the implementation gap in GAPS.md. Do not promote planned or documentation-only APIs to implemented ones.

| API or capability | Source path / export | Consumer or usage example | Test evidence | State |
| --- | --- | --- | --- | --- |
| Starter documentation checker (inherited tooling; not a library Action) | [`scan`](scripts/check_starter.py) and [.github/workflows/starter-readiness.yml](.github/workflows/starter-readiness.yml) | Existing starter-readiness workflow runs template and ready checks | [Run 46202880467](https://github.com/br3avery-maker/Actions-and-workflows/actions/runs/46202880467): template passed; ready failed on inherited blanks at `307f63d`. | Source-inspected; partial CI |

## Integration boundaries
A module's existence does not prove it is imported, connected, state-persistent, or used in a real client. Record all four stages separately when relevant.
