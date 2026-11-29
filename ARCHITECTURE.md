# Architecture and integration boundaries

## Components and dependency direction
Current components: [research intake](research/README.md), bibliography, temporary donor directory and consolidated findings directory, plus inherited [documentation checker](scripts/check_starter.py). No executable Action library exists yet. Proposed catalog and reusable workflow architecture is in issue #1.

## Data flow and state
Research source -> ledger entry -> inspection and consolidated findings -> ledger update -> eligible redundant donor removal after verification. Git commits and PRs preserve changes; source references identify upstream evidence. No runtime execution or scheduling is implied.

## Contracts and integration
Research contract is [research/README.md](research/README.md). The bibliography tracks identity, revision, status and findings. Future Action input/output and runner contracts are not yet implemented (GAP-001).

Keep domain logic reusable and host adapters separate when supported by the existing architecture. Do not create parallel services or move behavior merely to satisfy a diagram. Link decisions to PROJECT.md and actual source. No architecture document proves runtime behavior.
