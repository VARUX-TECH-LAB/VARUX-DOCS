# VARUX AXIS — Documentation Site

Static HTML documentation for **AXIS v0.2.0-preview · Developer Preview**.
No build step or package dependencies are required. Open index.html or serve the repository root:

```sh
python3 -m http.server 8000
```

AXIS is an experimental Rust database security proxy for PostgreSQL and MySQL.
Use disposable databases and synthetic data; the preview is not production-ready.
AXIS project-authored material is AGPL-3.0-only unless a file says otherwise;
see the [AXIS licensing scope](https://github.com/VARUX-TECH-LAB/AXIS/blob/v0.2.0-preview/docs/project/licensing.md).
This describes AXIS licensing; this documentation repository’s existing LICENSE is unchanged.

## Pages

- [API Reference](api-reference.html)
- [Approval Workflow](approval-workflow.html)
- [Architecture](architecture.html)
- [Audit & Evidence](audit-evidence.html)
- [AXIS Mimari Haritası](axis-map.html)
- [Changelog](changelog.html)
- [Configuration](configuration.html)
- [Deployment](deployment.html)
- [Documentation Guide](docs.html)
- [Error Codes](error-codes.html)
- [Failure & Recovery](failure-recovery.html)
- [FAQ](faq.html)
- [Getting Started](getting-started.html)
- [Glossary](glossary.html)
- [Overview](index.html)
- [Installation](installation.html)
- [Known Limitations](limitations.html)
- [TLS & Network Boundaries](mtls-network.html)
- [Native PG Wire Protocol](native-pg-protocol.html)
- [Operating Modes](operating-modes.html)
- [Operations](operations.html)
- [Drivers, Extended Query & MySQL](orm-extended-query.html)
- [Developer Preview Evaluation](pilot.html)
- [Policy & Decision Engine](policy-engine.html)
- [Request Lifecycle](request-lifecycle.html)
- [Security Model](security-model.html)
- [Security Review](security-review.html)
- [SQL Classification](sql-classification.html)
- [Testing & Verification](testing-verification.html)
- [Transactions](transactions.html)
- [Troubleshooting](troubleshooting.html)

## Sources

- [AXIS repository](https://github.com/VARUX-TECH-LAB/AXIS)
- [Release notes](https://github.com/VARUX-TECH-LAB/AXIS/releases/tag/v0.2.0-preview)
- [PG catalog-only account](https://github.com/VARUX-TECH-LAB/AXIS/blob/v0.2.0-preview/docs/operations/PG_CATALOG_ACCOUNT.md)

Each page links its source documents. Historical source statements are reconciled against
phase8 closure reports and the release notes; a design specification is not implementation proof.
The site workflow uploads the static repository to GitHub Pages; it has no compilation step.
