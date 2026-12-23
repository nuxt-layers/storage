# Storage

Storage provides secure, provider-neutral server-side custody of application file bytes. It lets source artefacts place, verify, retrieve, publish, copy, restrict and dispose of immutable files, with staged transfers, quota admission, qualified outcomes and isolated recovery. Sources own business file records, authorisation, content eligibility and lawful lifecycle.

## Status

The [public contract](CONTRACT.md) specifies the target Files v2 rebuild. Current package 0.0.0 is a private development implementation of the earlier object-store contract; it does not establish v2 conformance or production readiness. Existing consumers must pin their previously compatible revision until explicit migration. No production change is included in this preparation.

## Intended integration

Compose a framework-independent server instance with scoped object roles (uploads/private/public/backup), owner PostgreSQL ledger, qualified Clock, Error Normalisation and trusted source authority. Scheduler provides unattended maintenance; optional compatible Nuxt, UI and Theme Manager enable the operator workspace. The host injects a source-specific Files handle and supplies configuration; it never manages file protocols or credentials in browser code. New implementations and contract-conformant substitutes use only CONTRACT.md. The coordinated architecture and owner-side target revisions are listed in §11. All coordinated owner changes except the optional Theme Manager facet are merged. Real integration requires independent provider acceptance; the workspace additionally requires the accepted theme facet. Independent substitutes can use the documented target projections without provider implementations. Do not install current master expecting v2.

- [Public contract and reconciliation](CONTRACT.md)
- [Infrastructure requirements](infrastructure-requirements.json) and [capability declaration](capability.json)
- [Toolchain](toolchain.json) (direct declarations and lockfile synchronised; framework-managed Vite discrepancy recorded in CONTRACT.md)
- [Storage register](STORAGE-REGISTER.md)
- [Resources](RESOURCES.md), [Contributing](CONTRIBUTING.md), [Changelog](CHANGELOG.md)
