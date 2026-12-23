# Resources

Accepted architecture and conceptual design govern; provider documentation defines its own interfaces. References follow the current accepted default branch, not a claim of operational compatibility. See CONTRACT.md for reconciliation status.

## Normative project references

| Document | Purpose |
|---|---|
| [Architecture instructions](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) | Normative governing instructions |
| [Development protocol](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) | Normative development and acceptance gates |
| [Storage conceptual design](https://github.com/nuxt-layers/architecture/blob/master/docs/services/storage/services-record.md) | Normative target responsibilities and interfaces |
| [Storage artefact declaration](https://github.com/nuxt-layers/architecture/blob/master/docs/services/storage/artefact.json) | Normative catalogue metadata |
| [Declaration schemas](https://github.com/nuxt-layers/architecture/tree/master/schemas) | Normative declaration validation |
| [Information architecture](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/information.md) | Canonical information and owner interfaces |
| [Persistence](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/persistence.md) | Owner store and recovery boundaries |
| [Shared repository resources](https://github.com/nuxt-layers-test/development-tools/blob/master/docs/README.md) | Shared files and provisioning procedure |
| [Toolchain catalogue](https://github.com/nuxt-layers-test/development-tools/blob/master/toolchain-catalogue.json) | Normative selected toolchain versions |
| [Infrastructure connection and lifecycle contract](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) | Normative resource discovery, connection, protection and qualified time |
| [ADR-0001-capability-repositories-and-composition-shells](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0001-capability-repositories-and-composition-shells.md) | Accepted applicable decision |
| [ADR-0002-composition-supplied-persistence-and-capability-owned-schemas](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) | Accepted applicable decision |
| [ADR-0006-polyglot-persistence-and-data-store-security](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0006-polyglot-persistence-and-data-store-security.md) | Accepted applicable decision |
| [ADR-0008-independent-layer-delivery](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0008-independent-layer-delivery.md) | Accepted applicable decision |
| [ADR-0009-headless-capability-layers](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0009-headless-capability-layers.md) | Accepted applicable decision |
| [ADR-0010-documentation-style](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) | Accepted applicable decision |
| [ADR-0011-content-rich-text-help-and-internationalisation](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) | Accepted applicable decision |
| [ADR-0012-trivial-composition](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) | Accepted applicable decision |
| [ADR-0013-development-toolchain-baseline](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) | Accepted applicable decision |
| [ADR-0014-hosting-and-storage-providers](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0014-hosting-and-storage-providers.md) | Accepted applicable decision |
| [ADR-0016-controlled-layer-specialisation-and-composition](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) | Accepted applicable decision |
| [ADR-0017-tenant-hierarchy-and-accountable-digital-control](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md) | Accepted applicable decision |
| [ADR-0018-policy-governance-and-commercial-entitlements](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0018-policy-governance-and-commercial-entitlements.md) | Accepted applicable decision |
| [ADR-0019-framework-independent-software-architecture](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0019-framework-independent-software-architecture.md) | Accepted applicable decision |
| [ADR-0022-cohesive-domain-architecture-and-shared-information](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) | Accepted applicable decision |
| [architecture-standard](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/architecture-standard.md) | Applicable normative standard |
| [capability-standard](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) | Applicable normative standard |
| [composition-standard](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/composition-standard.md) | Applicable normative standard |
| [engineering-standard](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/engineering-standard.md) | Applicable normative standard |
| [identity-and-access-standard](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/identity-and-access-standard.md) | Applicable normative standard |
| [nuxt-layer-standard](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/nuxt-layer-standard.md) | Applicable normative standard |
| [presentation-standard](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md) | Applicable normative standard |
| [privacy-standard](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) | Applicable normative standard |
| [security-standard](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) | Applicable normative standard |
| [typescript-package-standard](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/typescript-package-standard.md) | Applicable normative standard |
| [clock public contract](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) | Provider or recipient boundary; status and gaps in CONTRACT.md |
| [error-normalisation public contract](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) | Provider or recipient boundary; status and gaps in CONTRACT.md |
| [scheduler public contract](https://github.com/nuxt-layers/scheduler/blob/master/CONTRACT.md) | Provider or recipient boundary; status and gaps in CONTRACT.md |
| [theme-manager public contract](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) | Provider or recipient boundary; status and gaps in CONTRACT.md |
| [ui public contract](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) | Provider or recipient boundary; status and gaps in CONTRACT.md |
| [audit public contract](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) | Provider or recipient boundary; status and gaps in CONTRACT.md |
| [message-queue public contract](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md) | Provider or recipient boundary; status and gaps in CONTRACT.md |
| [logging public contract](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) | Provider or recipient boundary; status and gaps in CONTRACT.md |
| [reporting public contract](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md) | Provider or recipient boundary; status and gaps in CONTRACT.md |
| [configuration public contract](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) | Provider or recipient boundary; status and gaps in CONTRACT.md |
| [identity public contract](https://github.com/nuxt-layers/identity/blob/master/CONTRACT.md) | Provider or recipient boundary; status and gaps in CONTRACT.md |
| [authentication public contract](https://github.com/nuxt-layers/authentication/blob/master/CONTRACT.md) | Provider or recipient boundary; status and gaps in CONTRACT.md |
| [authorisation public contract](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md) | Provider or recipient boundary; status and gaps in CONTRACT.md |
| [iam-integration public contract](https://github.com/nuxt-layers/iam-integration/blob/master/CONTRACT.md) | Provider or recipient boundary; status and gaps in CONTRACT.md |
| [publisher public contract](https://github.com/nuxt-layers/publisher/blob/master/CONTRACT.md) | Provider or recipient boundary; status and gaps in CONTRACT.md |
| [privacy public contract](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) | Provider or recipient boundary; status and gaps in CONTRACT.md |
| [legal-compliance public contract](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) | Provider or recipient boundary; status and gaps in CONTRACT.md |
| [integrations public contract](https://github.com/nuxt-layers/integrations/blob/master/CONTRACT.md) | Provider or recipient boundary; status and gaps in CONTRACT.md |

## Informative technical references

The approved Storage conceptual record and architecture RESOURCES.md specify applicable standards and reviewed revisions; these references support implementation, not certification.

| Resource | Purpose |
|---|---|
| [AWS S3 API](https://docs.aws.amazon.com/AmazonS3/latest/API/Welcome.html) | Protocol, signing, multipart and conditional operations; verify selected S3-compatible provider semantics |
| [AWS SDK for JavaScript v3](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/) | Candidate provider adapter |
| [PostgreSQL documentation](https://www.postgresql.org/docs/current/) | Owner ledger transactions and isolation |
| [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) and [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111) | HTTP semantics and caching |
| [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) | HTTP problem details |
| [NIST SP 800-209](https://csrc.nist.gov/pubs/sp/800/209/final) | Storage infrastructure security |
| [NIST SP 800-88 Rev. 2](https://csrc.nist.gov/pubs/sp/800/88/r2/final) | Sanitisation evidence |
| [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) | Applicable security verification |
| [WCAG 2.2](https://www.w3.org/TR/WCAG22/) | Workspace accessibility |
| [Nuxt documentation](https://nuxt.com/docs) | Optional layer and transport |
| [Node.js stream API](https://nodejs.org/api/stream.html) | Bounded byte streaming and backpressure |

Use exact selected provider documentation and capability evidence at implementation acceptance; no provider-specific SDK surface in Files.
