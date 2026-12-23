# Storage register — target and existing status

Target contract is not implemented or verified. Existing source and prior register are historical evidence only: [previous register](https://github.com/nuxt-layers/storage/blob/6ea3571cead54101dd29448a7cc37dc22fdb9e56/STORAGE-REGISTER.md). Sources register business content and controller obligations separately.

| Mechanism | Ownership and data | Isolation, access and lifecycle |
|---|---|---|
| Uploads | Storage private staged bytes, multipart attempts | Exact scope; bounded grants; 24h staging expiry and incomplete multipart cleanup; no ordinary read |
| Private | Verified immutable file bytes and technical metadata | Scope and current source authority; mediated delivery or bounded eligible signed GET; removal with verified stages |
| Public | Verified explicitly published immutable bytes | Public GET only, no listing/write; approved origin and bounded residual cache/issued exposure |
| Backup | Verified logical copies and manifests | Private scoped same-residency role; daily checkpoint default; latest live protection retained; default 30-day post-removal window subject to lawful deadline or hold |
| PostgreSQL storage schema | Storage ledger: claims, intents, reservations, technical facts, restrictions, disposal/recovery evidence, outbox, usage | Separate owner runtime/migration/diagnostic credentials; transactional scope checks; retain only necessary evidence, idempotency and exclusions until all possible restore effects reconciled |
| Independent physical protection | Infrastructure-owned snapshots and keys; potentially copies of bytes and records | Independent encrypted custody and isolated recovery; retention and actual erasure evidenced by Infrastructure, not inferred from live deletion |
| Synthetic filesystem/memory | Synthetic development/test only | No real personal data or production preview; test lifecycle only, never fallback |
| Optional display cache | Qualified authorised health/usage only | ≤60s, policy/scope-bound, invalidate on change, never admission or access decision |
| Browser | No Storage cookies or persistence | Grant bearer material transient and secret; no persistent exposure introduced by Storage |

Arbitrary file bytes and opaque actor/operation/scope references may be personal data. The source/controller owns purpose, consent if required, rights, retention, hold, sharing and lawful disposal; Storage enforces supplied scoped technical constraints and provides qualified evidence. No claim of global erasure or sanitisation from logical DELETE. No raw provider keys, credentials, names, grants, contents or paths in logs, events or metrics. No cross-owner data joins or shared refcounts. For full field and lifecycle contract see CONTRACT.md. Implementation must reconcile register with actual stores, migrations, permitted access and evidence before G2–G4.
