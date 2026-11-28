# Research intake

**Mission:** Develop a practical understanding of GitHub Actions and workflows by finding, inspecting, comparing, and extracting reusable engineering capabilities. Do not limit discovery to the initial 47 Marketplace candidates. See [project issue #1](https://github.com/br3avery-maker/Actions-and-workflows/issues/1).

## Where to work

- [BIBLIOGRAPHY.md](BIBLIOGRAPHY.md): the shared source ledger and processing queue; use it to avoid repeat work.
- [donors/](donors/): temporary public, redistributable research inputs (Markdown, link lists, examples, permitted source extracts). Prefer links to upstream repositories and documentation over copying complete repositories. Do not upload secrets, private material, or source of uncertain redistribution rights to this public repository.
- [findings/](findings/): consolidated research notes, comparisons, capability descriptions, extracted examples and evidence references. Use descriptive filenames; combine overlapping findings instead of creating one report for every source.

## Instructions for AI Studio and other research agents

Read the root AGENTS.md and the applicable AgentOps and project policies. Work in small independent batches; inspect the bibliography and existing findings before selecting queued or incomplete sources. Use a branch/PR where available. If the host cannot create branches, prepare the proposed file changes and return them for the repository maintainer to apply through the existing review path; do not bypass review.

1. Find existing actions, workflows, official documentation, reusable patterns, security controls and competing implementations. Record genuinely new sources in the ledger with a unique ID and canonical URL. Resolve Marketplace links to the actual upstream repository where possible; record the exact revision or immutable URL and access date.
2. Inspect actual upstream documentation and source (including action.yml/action.yaml, workflows, implementation and tests as appropriate). Record purpose, capabilities, inputs/outputs, prerequisites, runtime, permission and secret requirements, side effects, maintenance, license, compatibility and notable failure modes. Distinguish verified source facts from claims, hypotheses and runtime results.
3. Extract and consolidate useful knowledge into existing findings or a new well-scoped note. Link back to source IDs and exact revisions. Compare alternatives and surface concrete opportunities for experiments and reusable workflows. Keep runnable examples separate from claims that they have been tested. Never execute untrusted donor scripts or workflows simply to inspect them.
4. Update the bibliography entry with findings paths, provenance, license, evidence level, and status. Use queued, inspecting, partial, processed, duplicate, rejected or blocked. Record why for duplicate/rejected/blocked; point duplicates to the canonical record. A source can be processed without being suitable for adoption; a successful source inspection is not runtime verification.
5. **Consume the donor, keep the yield.** After all useful content has been extracted or deliberately excluded with a reason, check that the consolidated findings, source identity, exact revision or content hash, relevant attribution, and any necessary reproduction evidence survive without the donor copy. Mark the entry processed (or duplicate/rejected as applicable). Then remove the fully processed redundant temporary donor from donors/ as part of the same reviewed change. If nothing useful was found, record the reason and remove the copy under the same criteria. Do not retain processed donor piles for their own sake.
6. Before deletion, confirm the specific file is only a disposable intake copy, not the sole original, a required fixture, a canonical source, evidence needed for reproduction, or required license/notice text. Do not delete unrelated files, upstream repositories, incomplete/blocked donors, or history. If eligibility is uncertain, mark partial/blocked and explain what is missing. No deletion outside donors/ is authorized by this intake procedure.
7. Re-read the changed ledger and findings and verify all processed records resolve to their surviving outputs. If another agent edited the same entry, reconcile rather than overwrite it. Return a brief summary of sources processed, useful findings, remaining gaps, and donor files removed. No new runtime, scheduled workflow, deployment, release, or credential changes are authorized by research intake.

## Completion rule

The bibliography survives; useful knowledge survives; redundant temporary inputs do not. A processed donor is not a proven action. Use source-inspected, locally-tested, or runner-verified evidence labels accurately, with receipts for any test actually performed.
