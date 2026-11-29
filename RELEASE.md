# Release and publication controls

**Artifact identity:** No release artifact exists in the inspected repository tree/release listing. GAP-001 and GAP-002.

**Versioning / updates:** No library version or published release has been established. Select versioning and pinning after source and consumer contracts are investigated (GAP-002).

**Recovery and rollback:** No library release rollback has been tested. Reviewable source changes are preserved in Git; artifact rollback is GAP-002.

## Release acceptance
- Actual source and intended release bytes are inventoried, reviewed and hashed.
- Test results are tied to the exact candidate commit/artifact, not a different branch.
- External signer/account identity, publication destination, permissions and credentials are verified *only if in scope*.
- For Android, install/upgrade/back navigation/data retention are observed on target device before claiming device pass.
- For nsites, verify the **winning addressable event**, all referenced asset bytes, and user-visible retrieval; signature acceptance alone does not prove site availability.
- Deployment/publication requires a **separate explicit owner authorization**. This template does not trigger one.

- Resolve applicable [UI](UI.md), [security](SECURITY.md), [architecture](ARCHITECTURE.md) and [reuse](REUSE.md) acceptance criteria; document legitimate inapplicability and actual gaps. Update [CHANGELOG.md](CHANGELOG.md) with evidence and compatibility changes. A successful documentation gate is not release authorization.

- Include the MIT license, actual third-party notices and full applicable upstream license texts with every distributed artifact. Compare package contents to source; exclude private/unreviewed material. Preserve the AI attribution-correction notice. Licensing does not replace runtime or review gates.
