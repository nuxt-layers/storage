# Storage — Public contract

| Item | Declaration |
|---|---|
| Package | `@nuxt-layers/storage` |
| Classification | Platform service; technical ownership; framework-independent server TypeScript, optional Nuxt layer and workspace |
| Contract compatibility | **2**, target contract; package currently 0.0.0, private and unreleased |
| Authority | [Storage conceptual design](https://github.com/nuxt-layers/architecture/blob/master/docs/services/storage/services-record.md), [artefact declaration](https://github.com/nuxt-layers/architecture/blob/master/docs/services/storage/artefact.json), accepted architecture |
| Status | Documentation target for rebuild; existing source and prior contract are not proof of conformance |

## 1. Boundary and composition

Storage owns scoped file-byte custody, immutable placement, verification, staging, transfer grants, reservation and technical usage, operational ledger, restriction, disposal, protection and logical recovery. Objects and ledger are authoritative for bytes and technical claims respectively. Sources own business records, filenames, permissions, content eligibility, publication, reference changes, retention and disposal decisions. Subscription owns allowance, not Storage. IAM owns standing and effective decisions. Infrastructure owns allocated resources, credentials and independent physical recovery. No business catalogue, content scanning, editor, identity directory, pricing, general scheduler, audit store, search or cross-domain analytics. No cross-owner joins or provider SDK types in Files.

Target public entry points:
- `@nuxt-layers/storage/contracts`: all data and callable types below; no runtime infrastructure.
- `@nuxt-layers/storage/server`: `configureStorage`, `StorageError`, `isStorageError`; composed instance exposes `storageFor`, `storageTasks`, operator and contribution facets. Server only, usable independently of Nuxt.
- `@nuxt-layers/storage`: optional Nuxt integration; extend once, bind the same configured instance and trusted operator request resolver; workspace disabled by default.
- `@nuxt-layers/storage/presentation`: optional Vue workspace components (§9). No browser import of server, credentials, grant minting or direct store access other than a bounded issued transfer.
- Existing `/adapters/s3` is a legacy export, not required by v2 consumers; Storage owns protocol adaptation. Do not remove legacy exports in this documentation change.

Host creates one service instance per installation, supplies approved bindings and a registered source namespace/content-type allow-list, then injects that source's Files handle into the source. No mutable global configuration or host domain adapter. No package import by Files consumers at runtime; use public type-only contract or reproducibly generated structural equivalent. When implemented, select an accepted compatible release, not floating master. Target example (not an instruction to install current master):
```ts
const instance = await configureStorage(composition)
const files = instance.storageFor('reporting')
const result = await files.put(trustedContext, { ...upload, command, body })
if (result.outcome === 'confirmed') {
  // Source commits its own business reference using result.value.ref.
} // Otherwise reconcile the same intent, never assume custody or issue a new write.
```
Here `composition` is the typed StorageComposition below; `trustedContext` comes from source or shared gateway current authority, `command` from the source's stable business operation, and `upload`/body are validated file facts and byte stream. For failed source commit call release with original intent and current disposal authority. The optional Nuxt layer uses the same instance, with no second ledger. Host composition budget ≤50 capability-specific lines.

## 2. Shared values and authority

All declarations and return types in this document are normative target definitions, not current exported code. Strings called ID/ref/revision are opaque, non-empty bounded tokens (≤128 ASCII safe characters unless stated); no caller-chosen object refs. UTC instants are Clock canonical strings; elapsed durations use Clock elapsed arithmetic. Byte/count values are exact non-negative safe integers; aggregate amounts beyond safe integer range use canonical base-10 non-negative decimal strings (no leading zero except 0) throughout usage/allowance arithmetic. No JSON bigint or float quotas. SHA256 is 64 lower-case hex. Tenant/group IDs match [A-Za-z0-9_-]{1,64}; consumer slug [a-z][a-z0-9-]{1,31}. Reason ≤512 characters, no personal content/secrets. Reject unknown input fields, invalid enums, malformed IDs and inconsistent discriminants before side effects.

```ts
type ID = string
type Ref = string
type Revision = string
type Instant = string
type SHA256 = string
type Quantity = string // exact decimal integer
type Visibility = 'private' | 'public'
type Role = 'uploads' | 'private' | 'public' | 'backup'
type Coverage = 'complete' | 'partial' | 'unknown'
type Certainty = 'confirmed' | 'refused' | 'accepted' | 'pending' | 'unknown'
type Scope = { installationId: ID; consumer: string; dataRegion: ID } & (
  | { contextKind: 'tenant'; tenantId: ID; groupId: ID }
  | { contextKind: 'installation'; tenantId?: never; groupId?: never })
type Resource = { owner: string; type: string; id: Ref; scope: Scope }
type Actor = { kind: 'person'|'service'|'break-glass'|'guest'; ref: Ref;
  assertionRef: Ref; authenticatedAt: Instant; phishingResistant: boolean }
  | { kind: 'public' }
type Action = 'write'|'claim'|'read'|'list'|'publish'|'signed-delivery'|
  'disclose'|'restrict'|'release-restriction'|'dispose'|'export'|'status'|
  'maintenance'|'release'|'usage'|'operator'
type AuthorityFact = {
  scope: Scope; actor: Actor; action: Action; permission: string; resource: Resource;
  purpose: string; decisionRef: Ref; policyRevision: Revision;
  sourceRevisions: Readonly<Record<string, Revision>>;
  evaluatedAt: Instant; validUntil: Instant; outcome: 'allow'|'deny'|'unavailable';
  obligations: readonly string[]; procedureRef?: Ref; evidenceRef?: Ref
}
type Context = { scope: Scope; authority: AuthorityFact; additionalAuthority?: readonly AuthorityFact[];
  correlationId: ID; deadline: Instant; signal?: AbortSignal }
type Command = { idempotencyKey: ID; sourceRef: Ref }
type Change = Command & { expectedRevision: Revision }
type AllowanceScope = { kind: 'installation'; installationId: ID } |
  { kind: 'tenant'; installationId: ID; tenantId: ID } |
  { kind: 'group'; installationId: ID; tenantId: ID; groupId: ID } |
  { kind: 'consumer'; scope: Scope }
type Allowance = { scope: AllowanceScope; bytesLimit: Quantity|'unlimited';
  objectsLimit: Quantity|'unlimited'; revision: Revision; validFrom: Instant;
  validUntil: Instant; authorityRef: Ref; exceptionRef?: Ref; revoked: boolean }
type Eligibility = { resource: Resource; sourceRevision: Revision; size: number; sha256: SHA256;
  contentType: string; stage: 'storage-publication'|'storage-signed-delivery'|'storage-disclosure';
  purpose: string; decisionRef: Ref; assessmentRef?: Ref; policyRevision: Revision;
  outcome: 'eligible'|'ineligible'|'unknown'; validUntil: Instant }
type DisposalInstruction = { objectRef: Ref; instructionRef: Ref; policyRevision: Revision;
  disposition: 'dispose'|'hold'|'unknown'; holdOutcome: 'clear'|'held'|'unknown';
  validUntil: Instant; notBefore?: Instant; deleteBy?: Instant; procedureRef?: Ref; evidenceRef?: Ref }
type TimeEvidence = { status: 'qualified'|'degraded'|'unknown'; installationId: ID;
  observedAt: Instant; validUntil: Instant; reference: Ref }
```

Scope is the explicitly resolved installation/tenant/group and registered consumer, not a browser parameter. Personal files use the IAM personal group; organisational and shared files use the explicit owner group; publication does not remove ownership. Unrelated or parent tenants, membership elsewhere, platform administrator, payment and service credentials grant no implicit access. Installation custody cannot fabricate a tenant/group. Public actor only for independently eligible public disclosure, never mutation or discovery of protected existence. Authorised source supplies immutable exact-resource decisions (including additional publish, destination, signed delivery, procedure and evidence facts where required). These are Storage-local projections of source facts, not new IAM interfaces; provenance must be verified through trusted composition. No accepting self-asserted booleans or unchecked JSON. Validate action, resource, scope, actor, purpose, permitted obligations, revision, freshness, revocation and evidence references before disclosure, admission or irreversible effect, and on resume. Missing/unknown/expired/refused facts fail closed or fence accepted work. Require phishing-resistant assurance and authentication ≤5 minutes for privileged reconciliation, recovery, sensitive export, policy change and break-glass; recheck at commit. Unattended work uses independently authorised scoped workload, not a stored human session.

## 3. Results, input and operation types

```ts
type State = 'reserved'|'transferring'|'staged'|'verifying'|'committed'|'cancelling'|
 'cancelled'|'expired'|'rejected'|'uncertain'|'restricted'|'deleting'|'removed'
type ErrorCode = 'not-configured'|'adapter-refused'|'unauthenticated'|'not-authorised'|
 'tenant-mismatch'|'region-not-honoured'|'validation-failed'|'checksum-mismatch'|
 'not-found'|'already-exists'|'conflict'|'expired'|'quota-exceeded'|'limit-exceeded'|
 'rate-limited'|'constraint-blocked'|'evidence-unavailable'|'authority-unavailable'|
 'clock-unavailable'|'ledger-unavailable'|'provider-unavailable'|'outcome-unknown'|
 'recovery-blocked'|'integrity-failed'|'unclassified'
type SafeError = { code: ErrorCode; normalisedCode: `storage.${ErrorCode}`;
  messageKey: `storage.errors.${ErrorCode}`; correlationId: ID;
  category: 'invalid'|'unauthenticated'|'forbidden'|'not_found'|'conflict'|
    'throttled'|'unavailable'|'internal'|'unclassified';
  outcome: 'rejected'|'failed'|'cancelled'|'timed_out'|'uncertain'|'unknown'|'not_committed'|'committed';
  retry: 'no'|'conditional'|'unknown'; severity: 'warning'|'error';
  parameters?: Readonly<Record<string, string|number>>; retryAfterSeconds?: number }
type StageState = 'confirmed'|'pending'|'blocked'|'unknown'
type Stage = { stage: string; status: StageState; observedAt: Instant;
 evidenceRef?: Ref; expiresAt?: Instant; nextActionAt?: Instant; reason?: ErrorCode }
type Receipt = { operationId: ID; objectRef?: Ref; outcome: Certainty; state: State;
 revision: Revision; observedAt: Instant; stages: readonly Stage[]; error?: SafeError;
 retryEligible: boolean }
type Result<T> =
 | { outcome: 'confirmed'; value: T; receipt: Receipt }
 | { outcome: 'refused'; error: SafeError; receipt?: Receipt }
 | { outcome: 'accepted'|'pending'|'unknown'; receipt: Receipt }
type Query<T> = { outcome: 'confirmed'; value: T; observedAt: Instant; coverage: Coverage }
 | { outcome: 'refused'|'unknown'; error: SafeError; observedAt?: Instant }
type Bytes = AsyncIterable<Uint8Array> | ReadableStream<Uint8Array> | Uint8Array
type ObjectFacts = { ref: Ref; scope: Scope; visibility: Visibility; size: number;
 sha256: SHA256; contentType: string; state: State; revision: Revision;
 createdAt: Instant; verifiedAt: Instant; restrictedAt?: Instant; removedAt?: Instant }
type UploadFacts = { size: number; sha256: SHA256; contentType: string;
 visibility: Visibility; allowances: readonly Allowance[]; eligibility?: Eligibility }
type Transfer = { operationId: ID; transferId: ID; revision: Revision; expiresAt: Instant }
type Part = { partNumber: number; size: number; sha256: SHA256 }
type ReceivedPart = Part & { etag: string }
type Grant = { transferId: ID; url: string; method: 'PUT'|'GET';
 headers: Readonly<Record<string,string>>; expiresAt: Instant;
 size: number; sha256: SHA256; partNumber?: number; range?: ByteRange }
type UploadDelivery = { mode: 'signed'; grant: Grant; transfer: Transfer } |
 { mode: 'mediated'; transfer: Transfer } // send stream using put with same intent
type ByteRange = { start: number; endInclusive: number }
type Download = { info: ObjectFacts; body: AsyncIterable<Uint8Array>; range?: ByteRange }
type Page<T> = { items: readonly T[]; next: string|null; coverage: Coverage; observedAt: Instant }
type ScopeQuery = { state?: State; type?: string; from?: Instant; until?: Instant;
 consumer?: string; after?: string; limit?: number }
type Usage = { scope: Scope; liveBytes: Quantity|null; liveObjects: Quantity|null;
 reservedBytes: Quantity|null; reservedObjects: Quantity|null; uncertainBytes: Quantity|null;
 uncertainObjects: Quantity|null; stagedBytes: Quantity|null; backupBytes: Quantity|null;
 allowances: readonly Allowance[]; observedAt: Instant; coverage: Coverage; policyRevision: Revision }
type Exposure = { maxResidualUntil: Instant|null; stages: readonly Stage[] }
type PublicAddress = { url: string; cacheMaxAgeSeconds: number; exposure: Exposure }
type Protection = { objectRef?: Ref; checkpointRef?: Ref; revision: Revision;
 stages: readonly Stage[]; exposure: Exposure; observedAt: Instant }
type RecoveryPlan = { scope: Scope; checkpointRef: Ref; manifestRevision: Revision;
 isolatedTargetRef: Ref; policyRevision: Revision; procedureRef: Ref; expectedRevision: Revision }
type RecoveryPreview = { planId: ID; revision: Revision; expiresAt: Instant;
 objects: Quantity; bytes: Quantity; exclusions: Quantity; unknown: Quantity;
 coverage: Coverage; targetRef: Ref; impact: readonly Stage[] }
type RecoveryStatus = { recoveryId: ID; revision: Revision;
 state: 'isolated'|'verifying'|'verified'|'releasing'|'released'|'cancelled'|'blocked'|'unknown';
 processed: Quantity; excluded: Quantity; uncertain: Quantity; total: Quantity|null;
 checkpointRef: Ref; stages: readonly Stage[]; observedAt: Instant;
 achievedRecoveryPointHours: number|null; achievedRecoveryTimeHours: number|null }
type ManifestEntry = { ref: Ref; size: number; sha256: SHA256; contentType: string;
 visibility: Visibility; revision: Revision; restrictionRef?: Ref; disposalRef?: Ref }
type Manifest = { schemaVersion: 1; scope: Scope; checkpointRef: Ref; revision: Revision;
 observedAt: Instant; entries: readonly ManifestEntry[]; next: string|null }
type ManifestTransfer = { manifest: Manifest; open(ref: Ref): Promise<Query<Download>> }
type ImportItem = { oldRef: Ref; result: Result<ObjectFacts> }
type HealthState = 'ready'|'degraded'|'unavailable'|'unknown'
type Health = { roles: Readonly<Record<Role, HealthState>>; ledger: HealthState; time: HealthState;
 capacity: HealthState; checkpoint: HealthState; evidence: HealthState;
 maintenance: HealthState; observedAt: Instant; coverage: Coverage; checkpointAgeSeconds: number|null }
type EffectiveConfiguration = { revision: Revision; appliedAt: Instant; validUntil: Instant;
 provenance: Readonly<Record<string, Ref>>; status: 'valid'|'invalid'|'unknown';
 values: StorageSettings; bindingStatus: Readonly<Record<Role, HealthState>>;
 rotationStatus: HealthState }
```

Commands return discriminated results, not thrown domain errors; typed errors at the boundary of invalid composition or a stream interrupted after confirmed start are `StorageError` with `details: SafeError` and optional original receipt. `isStorageError(value: unknown, code?: ErrorCode): value is StorageError` checks safely; `StorageError extends Error` has readonly code/messageKey/details. Unclassified exceptions produce safe qualified uncertainty, never fabricated effect. Queries are qualified, with absent measurements null, not invented zero. Confirmed command receipt has confirmed outcome and typed value; a rejected command proves requested effect absent, not merely an exception. Unknown before durable acceptance still identifies the stable attempt for reconciliation; prior durable operation IDs cannot be discarded. No bearer grant is included in a status query or log.

## 4. Files and operator surface

```ts
interface StorageService {
 put(c: Context, i: UploadFacts & { command: Command; body: Bytes }): Promise<Result<ObjectFacts>>
 signUpload(c: Context, i: UploadFacts & { command: Command }): Promise<Result<UploadDelivery>>
 multipart: {
  start(c: Context, i: UploadFacts & { command: Command; partCount: number }): Promise<Result<Transfer>>
  signPart(c: Context, i: Part & { transferId: ID; command: Change }): Promise<Result<UploadDelivery>>
  complete(c: Context, i: { transferId: ID; parts: readonly ReceivedPart[]; command: Change }): Promise<Result<Transfer>>
  abort(c: Context, i: { transferId: ID; command: Change }): Promise<Result<null>>
 }
 claim(c: Context, i: { transferId: ID; command: Change; eligibility?: Eligibility }): Promise<Result<ObjectFacts>>
 get(c: Context, i: { ref: Ref; range?: ByteRange }): Promise<Query<Download>>
 head(c: Context, i: { ref: Ref }): Promise<Query<ObjectFacts>>
 list(c: Context, q?: ScopeQuery): Promise<Query<Page<ObjectFacts>>>
 copy(c: Context, i: { ref: Ref; destination: Context; visibility: Visibility;
  allowances: readonly Allowance[]; command: Command; eligibility?: Eligibility }): Promise<Result<ObjectFacts>>
 signDownload(c: Context, i: { ref: Ref; filename?: string; range?: ByteRange;
  eligibility: Eligibility }): Promise<Result<Grant>>
 publicUrl(c: Context, i: { ref: Ref }): Promise<Query<PublicAddress>>
 restrict(c: Context, i: { ref: Ref; instructionRef: Ref; command: Change }): Promise<Result<Protection>>
 releaseRestriction(c: Context, i: { ref: Ref; instructionRef: Ref; command: Change }): Promise<Result<ObjectFacts>>
 remove(c: Context, i: { ref: Ref; instruction: DisposalInstruction; command: Change }): Promise<Result<Protection>>
 release(c: Context, i: { operationId: ID; instruction: DisposalInstruction; command: Change }): Promise<Result<Protection>>
 disposalStatus(c: Context, i: { id: ID }): Promise<Query<Protection>>
 usage(c: Context, q?: ScopeQuery): Promise<Query<Usage>>
 operationStatus(c: Context, i: { id: ID; command?: never } | { command: Command; id?: never }): Promise<Query<Receipt>>
 exportManifest(c: Context, i: { refs: readonly Ref[]; checkpointRef: Ref; after?: string; limit?: number }): Promise<Query<ManifestTransfer>>
 importManifest(c: Context, i: { manifest: Manifest; open(ref: Ref): Promise<Bytes>;
  allowances: readonly Allowance[]; command: Command }): Promise<Result<readonly ImportItem[]>>
}
interface StorageOperations extends Pick<StorageService, 'disposalStatus'|'usage'|'operationStatus'> {
 listOperations(c: Context, q?: ScopeQuery): Promise<Query<Page<Receipt>>>
 reconcile(c: Context, i: { id: ID; reason: string; command: Change }): Promise<Result<Receipt>>
 health(c: Context): Promise<Query<Health>>
 protectionStatus(c: Context, q?: ScopeQuery): Promise<Query<Page<Protection>>>
 previewRecovery(c: Context, i: RecoveryPlan): Promise<Query<RecoveryPreview>>
 startRecovery(c: Context, i: { planId: ID; approvalRef: Ref; command: Change }): Promise<Result<RecoveryStatus>>
 recoveryStatus(c: Context, i: { id: ID }): Promise<Query<RecoveryStatus>>
 cancelRecovery(c: Context, i: { id: ID; reason: string; command: Change }): Promise<Result<RecoveryStatus>>
 releaseRecovery(c: Context, i: { id: ID; sourceReplayEvidence: readonly Ref[]; approvalRef: Ref;
  command: Change }): Promise<Result<RecoveryStatus>>
 effectiveConfiguration(c: Context): Promise<Query<EffectiveConfiguration>>
}
```

Lost response: operationStatus with command resolves the original receipt by verified scope, sourceRef and idempotencyKey, using the existing intent fingerprint; absent only after authoritative ledger lookup; ledger failure or unqualified result is unknown. Source commands retaining a receipt use id instead. No mutation or new provider call from status. For expected source state compare revision before effect.

Source-specific permission is required for each Files action, with separate current claim/publication, destination, disclosure, restriction, hold/disposal and export authority as applicable. Cross-tenant copy checks each scope independently and residency compatibility; streaming when native safe scoped copy unavailable. Source status/usage restricted to own scope. Operator operations require §8 permissions; operator has no implicit access to bytes. Release explicitly communicates failed source commit; claimed bytes are never inferred orphaned from missing business reference. On removal of already absent owned ref, return the original verified removal evidence (never infer absence from an unknown observation).

Queries default 100, max 1000, stable creation time + opaque ID; half-open UTC time range, opaque cursor bound to snapshot, policy revision, scope and query, reject expired/changed cursors. Coverage indicates completeness; no raw provider enumeration. Range inclusive endpoints, non-negative and within actual size; empty object has no range. Download stream respects backpressure, cancellation and no-progress bound; partial read is not complete verification, late failure closes with qualified error and fences corrupted custody. Type allow-list is exact source-registered canonical media type; filename is bounded safe attachment hint (≤255 characters, no controls/path separators). No source-owned path or custom provider metadata.

## 5. Custody, concurrency and protection semantics

### 5.1 Custody, protection and admission

**STO-02 — reserve, upload, settle.** Each write, copy or publication requiring new bytes first reserves expected logical bytes and one object against the versioned effective allowance of every applicable scope: installation, tenant, optional group and consumer where specified. Apply all limits cumulatively; an explicitly unlimited scope remains subject to physical capacity and transfer limits. Subscription/source authority supplies the allowance, its scope, revision, validity and permitted exception; Storage owns admission and measurements, not entitlement. No missing allowance defaults to unlimited. A reduced allowance prevents new admissions above the new limit, not existing authorised reads; outstanding reservations retain their original cap until expiry unless the authority explicitly revokes them. Never settle a revoked or expired reservation. Admission is serialisable across workers and atomically checks the sum of verified live custody, outstanding reservations and unresolved possible writes. Release only when absence or accounted custody is established. Keep uncertain capacity charged until reconciliation. Measure physical/staged/backup bytes separately; provider overhead is not an extra billable logical object. No cross-scope deduplication, shared refcount or user-supplied key.

**STO-04 — binding and transfer.** Each operation receives trusted source identity, caller and exact scope, authorised action/resource and effective constraints (§2). Validate media type against the source's declared allow-list, exact non-negative size, SHA-256 and requested destination visibility. Tenant and group identifiers remain bounded 1–64 ASCII letters, digits, underscore or hyphen; consumer names are registered lower-case slugs of 2–32 characters. Object refs are opaque and generated by Storage; consumers must never construct or parse them. Idempotency keys are 1–128 safe ASCII characters, reason text at most 512 characters, no secrets or personal content. Validate structured value cardinality and schema versions; reject unknown required fields and invalid enum values before provider access. A direct stream, signed single upload or multipart upload always enters private staging, with a unique generated object identity. A transfer intent is accepted durably before exposing a grant or accepting bytes. A grant binds operation, object, allowed method, required headers, scope, size/digest expectations, part number where relevant, expiry and decision revision. Require exact provider enforcement where possible; if signed PUT cannot enforce a security-critical limit, use a bounded server-mediated stream instead. Sign only staging writes; no overwrites of committed objects. Grant possession is a bearer capability only for that bounded transfer. Browser upload cannot claim, publish, delete, list or sign another grant. A completed staged transfer is not available for ordinary read.

For multipart, declare each part's number, length and digest before signing; only the final part may be below 5 MiB. Use contiguous numbers, bounded count and total length; provider tags identify received parts but do not establish digest equality. Completion validates the ordered manifest against actual parts, seals the attempt against further mutation and assembles bytes. Abort disallows new grants and cleans parts after outstanding grants cannot recreate them. A superseded or repeated grant cannot change a committed result. Stream all verification within bounded memory; verify complete length and SHA-256 from actual bytes, never from untrusted metadata or ETag.

Claim verifies the sealed staged bytes and source authority. Seal means provider-enforced immutable generation/conditional copy or confirmed cessation of all outstanding write grants; otherwise wait for expiry and reconcile. Copy to an immutable protected destination, verify its actual bytes independently, and use that verified immutable generation for subsequent publication. Verify destination integrity before confirming custody. For public placement use only verified immutable content and a provider operation that atomically makes those exact bytes visible; if the provider cannot establish this guarantee, refuse public placement. A private claim settles reservation and makes a private reference available. A public claim or visibility change requires a separate explicit current publication/eligibility decision before placement in the public role. Verify bytes in protected custody first and use a publication transition which cannot expose unverified content. Publication is not inferred from requested visibility. Return an immutable reference and qualified receipt. Repeated claim returns the same reference, not another copy. Remove staging only after verified destination and durable commit; reconcile interrupted cleanup. If the source cannot commit its own file reference, it submits release; it must retain the intent identifier until source outcome is resolved. Storage never infers abandonment of claimed bytes solely from a missing business reference.

Read/head/list use the technical ledger and current authority, not raw bucket enumeration. Get streams verified immutable bytes and metadata, optionally a single validated byte range; range delivery is not a fresh whole-file integrity proof. Check current custody and access before starting delivery. Detect integrity failures, fence affected objects and initiate investigation; report partial stream failure without claiming complete delivery. Copy is an independent immutable object with a new reference and admission; the source owner controls changing business references. Cross-tenant copies require separate explicit authority on both sides, compatible residency and a new destination reservation; no shared physical key or automatic access inheritance. Use streaming transfer when scoped provider credentials cannot perform safe native copy. Replacement is copy/new put plus source reference change and independently authorised disposal.

Private delivery defaults to mediated streaming for immediately revocable/sensitive access. Where policy permits residual bearer exposure, sign GET for a specific immutable private reference and bounded expiry; filename is a validated optional content-disposition hint, never a provider path. Public delivery uses a configured public origin and a verified published reference, with no anonymous listing. Public URLs are not permission for other operations. Public origin, CDN and signed URL behaviour must meet §4, including bounded residual exposure; never silently replace protected access with public access.

### 5.2 States, concurrency and certainty

| Function / state transition | Trigger and preconditions | Behaviour and invariants | Result and certainty |
|---|---|---|---|
| Begin → reserved | Valid new intent, current authority, available capacity and evidence | Allocate operation, reference and reservation atomically | Accepted, or refused without provider effect |
| Reserved → transferring → staged | Direct/signed/multipart bytes | Private, attempt-scoped staging; bounded grants; enforce size, part and deadline constraints | Pending until transfer confirmed; unknown on ambiguous provider effect |
| Staged → verifying → committed | Complete sealed transfer and current claim/publication authority | Verify actual bytes, fence mutations, verify destination, atomically settle reservation and record custody/event | Confirmed receipt, or pending/unknown until reconciled |
| Reserved/transferring/staged → cancelling → cancelled/expired | Owner abort or deadline | Stop new grants; clean after last grant expiry; release reservation only on verified cleanup | Pending or confirmed cancellation; never claim bytes absent while unknown |
| Verifying → rejected/uncertain | Invalid bytes, authority failure or provider interruption | Quarantine inaccessible bytes; clean or reconcile; never publish; retain capacity for possible bytes | Refused only when effect known absent; otherwise pending/unknown |
| Committed → restricted | Owner restriction, corruption, recovery fence or approved disposal | Deny new reads/grants/publication; revoke mediated access and initiate required purge | Restriction receipt plus residual issued-grant/cache exposure |
| Restricted → committed | Current source release-of-restriction authority, integrity and no conflicting disposal/hold constraint | Restore permitted access only after checks; never resurrect erased objects | Confirmed or refused/pending |
| Committed/restricted → deleting → removed | Current source disposal decision, resolved hold, required procedure and evidence | Fence access before deletion; verify live/staging/replica removal and account for residual copies | Qualified removal receipt, not global erasure |
| Unknown/pending → reconciled | Due work or authorised intervention | Inspect exact intent and provider observations, retry only safe conditional effects, verify before state change | Confirmed, refused, still pending or unknown |
| Restore isolated → verified → released | Approved independent recovery target, source manifests and current authorisation | Verify digests, reconcile restrictions, deletion, scope, policy and ledger; selectively release surviving objects | Per-object and overall recovery evidence; no automatic promotion |

Operations have an immutable intent fingerprint and a source-scoped idempotency key. A duplicate matching request returns the original operation/reference and current outcome, subject to current authority; a conflicting request returns conflict without another effect. Retain idempotency records for at least the greater of the configured retry horizon and outstanding grant/recovery window. All transitions use expected revision and a single fenced writer per operation/object; claims, aborts, restrictions and deletion cannot race into a second accepted state. Provider operations and database commits are not a distributed atomic transaction: persist intent before the provider effect and reconcile independently. A timeout never proves failure. Return accepted only after durable acceptance, confirmed only when the promised effect and corresponding ledger transition are established, refused only when no requested effect occurred, otherwise pending or unknown. An unknown operation is not retried under a new identity.

### 5.3 Disposal, backup, recovery and portability (STO-03, STO-07)

The source owner resolves references, restrictions, statutory retention and holds before authorising disposal. Accept a versioned instruction for exact objects, not arbitrary provider prefixes. On deletion prevent new grants, fence in-flight changes, verify live and staged absence, account for replicas, initiate supported cache purge and track previously issued links until expiry. Record each stage as confirmed, pending, blocked or unknown, with time, evidence and next eligible action. No immediate revocation claim for issued bearer links, public caches or recipient copies. A hold prevents disposal but does not automatically permit disclosure. Refuse conflicting instructions, including removal of a held object, until the source authority resolves them. For a live object retain at least one verified logical backup until authorised removal; the default 30-day removal window starts at verified live removal. Keep the latest verified protection of live bytes even if older than the rolling checkpoint window. For deleted bytes apply the tighter lawful deadline unless a resolved hold requires longer retention; report independent snapshot exposure separately.

Maintain application-file protection in the distinct backup role, using verified immutable copy manifests, daily checkpoints by default, same residency and independent scoped protection. Backup creation and expiry honour source retention/hold instructions. Default logical backup checkpoint retention is 30 days, with live-object protection and deletion retention as defined above, subject to a shorter lawful disposal requirement or expressly authorised hold; require provider lifecycle and independent snapshot retention evidence to claim actual expiry. Infrastructure owns physical independent snapshots, their encryption/key custody, downtime, retention and disaster recovery; Storage supplies manifests, exclusions, consistency checkpoints and logical recovery verification. A provider bucket backup alone is not independent disaster protection. Never treat live removal as snapshot erasure.

Recover to an isolated target. Verify manifest identity, region, exact checkpoint and digests; compare ledger and provider state. Source owners supply current surviving deletion/restriction instructions and authoritative references; keep exclusions independently recoverable for at least the longest possible backup age plus reconciliation horizon. Missing manifest, unresolved hold or scope, or incomplete replay blocks affected release. Reconcile quotas and pending writes; release only verified surviving objects after current authority and explicit recovery approval. Report achieved recovery point/time, omissions and residual exposure. Target daily recovery point (24 hours) and 8-hour logical restoration for a 100 GiB protected representative dataset on a qualified provider; measure actual results. Do not promise infrastructure-wide atomic recovery.

Export/import or provider migration uses authorised manifest version 1 (UTF-8 JSON with scope, logical references, technical facts, checkpoint and verified SHA-256) and separately streamed bytes, never credentials or bearer URLs. No business-record export. Import validates every object and destination authority/residency, reserves capacity, reports per-item confirmed/refused/unknown and maps old references to new where needed. Recovery preserves logical references only for the same installation and verified ownership; ordinary import creates new references. Migrate with approved inventory, write fence or reconciled change window, verified copy, consumer reference continuity, rollback until cutover and authorised source disposal afterwards. No silent cross-region replication.

### 5.4 Work, limits and reliability (STO-05)

Durable work is owned by Storage; Scheduler invokes published handlers, not private tables. Reconcile pending operations and expired grants every 5 minutes; reconcile usage and provider inventory hourly in bounded pages; create logical backup checkpoint daily; apply due disposal/backup expiry hourly; relay retained events continuously or at most every minute when enabled. Run on startup before accepting affected writes after interruption. One fenced execution per scope/job; missed periods resume from durable cursor, coalesce overlapping observations, never duplicate backups/claims. Retry transient errors with bounded exponential backoff (5 seconds to 15 minutes, at most 10 automatic attempts before intervention); unknown effects are reconciled before retries. Recheck authority and applicable constraints before each irreversible step; automated work uses a scoped service identity, not stale human credentials. Cancellation stops future steps, not already confirmed effects. Operators may reconcile or resume only via the same controlled transition. Workflow supplies a required procedure outcome where policy requires one, not Storage's technical state machine.

Default limits (§6) bound stream size, part count, active transfers, page size, work batches and timeouts. Enforce fair admission per scope and installation; throttle or refuse before exhaustion; an overloaded tenant cannot monopolise worker slots, ledger connections, staging or egress. Use streaming with at most 16 MiB application buffering per active transfer, no whole-file memory requirement. Bound provider control calls to 30 seconds, no-progress transfer timeout to 60 seconds and transfer intent to 24 hours; return a durable pending receipt when work exceeds synchronous request budget (2 seconds for control commands excluding streaming). On loss of ledger or current authority, block affected new operations; do not bypass state with provider calls. On provider outage preserve durable state and report unavailable/unknown. Independent ready scopes remain usable; no fallback store, invented success, or silent region relocation. Missing diagnostic/analytics service does not undo committed custody.


### 5.5 Further observable rules

A signed grant is an exact method, HTTPS endpoint, headers, length/digest, immutable attempt and expiry (earliest of authority, intent, provider and configured grant bounds). If unsafe provider constraints cannot be enforced, return mediated mode and require same stable intent; no silent successful upload. For multipart, each signPart fixes part facts; repeat only matching facts, otherwise conflict. Mediated part transfer is not permission to write the committed role; if the provider cannot safely enforce multipart grant constraints, restart as a fenced mediated whole-file attempt under the original intent. A grant replay after claim cannot mutate committed generation. Public claim requires a separate eligibility and publish decision; public URLs only for published current references. Expiry/abort may remain pending until outstanding grants expire and verified cleanup; unsure bytes stay charged.

Scope-level quotas serialise the exact sum of live, held and uncertain bytes/objects against all applicable allowances. Missing, expired or conflicting allowance refuses new admission. Changed allowance blocks new admissions, but existing reservations retain original cap until expiry/revocation. Copy and import create independent reservations; import per-item idempotency is derived deterministically from parent operation and manifest ref, with no new intent on unknown. Manifest page is bounded to maxPageSize and a consistent checkpoint; streams separately reauthorise; no credentials, paths or signed URLs in exported JSON. Only isolated verified same-installation recovery preserves refs; ordinary import returns new refs. Recovery release needs current source manifests/exclusions and quota reconciliation before visibility. Checkpoint and per-object stages distinguish actual verified removal, backup expiry, residual grants/cache, snapshots and recipient copies. Logical deletion does not claim sanitisation or lawful erasure.

## 6. Configuration and infrastructure

```ts
type Connection = { allocationId: ID; dataRegion: ID; endpoint: string; providerRegion: string;
  addressing: 'path'|'virtual-host'; bucket: string; credentialRef: Ref; policyEvidenceRef: Ref }
type LedgerBinding = { allocationId: ID; runtimeConnectionRef: Ref; migrationConnectionRef: Ref;
 diagnosticConnectionRef: Ref; schema: 'storage'; compatibilityEvidenceRef: Ref }
type ResourceBindings = { provider: 's3'|'filesystem'|'memory'; dataRegion: ID;
 roleBindings: Readonly<Record<Role, Connection>>; ledgerBinding: LedgerBinding;
 independentProtectionEvidenceRef: Ref }
type StorageSettings = {
 publicEnabled: boolean; publicBaseUrl?: string; signedUrlSeconds: number; stagingHours: number;
 maxObjectBytes: number; maxParts: number; minPartBytes: number;
 maxActiveTransfers: number; maxScopeTransfers: number; maxBufferedBytes: number;
 controlTimeoutSeconds: number; noProgressSeconds: number; intentHours: number;
 maxPageSize: number; maintenanceBatchSize: number; retryHorizonDays: number; maxAttempts: number;
 backoffMaxSeconds: number; backupIntervalHours: number; backupRetentionDays: number;
 recoveryPointHours: number; recoveryTimeHours: number; maxEvidenceBacklog: number;
 maxStagedBytes: number; observationTtlSeconds: number; publicCacheMaxAgeSeconds: number;
 workspaceEnabled: boolean; maintenanceCadences: {
  reconcileSeconds: number; inventorySeconds: number; checkpointSeconds: number;
  disposalSeconds: number; relaySeconds: number }
}
type SourceRegistration = { consumer: string; allowedContentTypes: readonly string[];
 quotaPolicy: Ref; policyRevision: Revision }
type SettingsSnapshot = { settings: StorageSettings; revision: Revision; validUntil: Instant;
 provenance: Readonly<Record<string, Ref>>; appliedAt: Instant }
type SecretResolver = (credentialRef: Ref) => Promise<Readonly<{ accessKeyId: string;
 secretAccessKey: string; sessionToken?: string }>>
type LedgerConnectionResolver = (connectionRef: Ref) => Promise<string> // protected PostgreSQL connection string
type StorageComposition = {
 installationId: ID; mode: 'live'|'synthetic-development'|'synthetic-test';
 bindings: ResourceBindings; settings: SettingsSnapshot; sources: readonly SourceRegistration[];
 resolveObjectCredential: SecretResolver; resolveLedgerConnection: LedgerConnectionResolver;
 clock: ClockBinding; authority: AuthorityBinding; normaliseError: ErrorBinding;
 maintenance?: MaintenanceBinding; // mandatory for unattended live mode
 operatorResolver?: (request: unknown, permission: OperatorPermission, resource?: Ref) => Promise<Context|null>
}
interface StorageInstance {
 storageFor(consumer: string): StorageService
 storageTasks(): readonly TaskRegistration[]
 operations: StorageOperations
 contributions: Contributions
 readiness(): Promise<Health>
 close(): Promise<void>
}
declare function configureStorage(config: StorageComposition): Promise<StorageInstance>
```

Protected resolvers supplied by trusted composition are credential/configuration access, not a host-implemented storage adapter. Runtime credential must not access migration or diagnostic connection. ResourceBindings is a Storage-owned projection of the Infrastructure allocation, not a new Infrastructure schema. The allocation itself follows the existing infrastructure public discovery and connection files. Four independently scoped role resources, same approved data region, distinct buckets; uploads private, 24h staged expiry and incomplete multipart cleanup; private protected; public read-only published objects, no anonymous list/write; backup private logical protection. Public role remains bound and unused when disabled. Verify provider support for conditional immutable copy, signed constraints, checksums, expiry, least privilege and independent protection; reject unqualified grants or effects. Approved production S3 and isolated Desktop SeaweedFS are not presumed interchangeable. Resolve `object-storage` four times and `application-postgresql` owner allocation through Infrastructure's canonical catalogue; no bootstrap, admin credential or raw provider emergency path. The `storage` PostgreSQL owner schema holds durable intent, reservation, outbox, custody, restriction, disposal and recovery evidence; bytes remain in object store. Both are mandatory live resources; no mandatory broker or cache. Extra independent physical snapshots are an Infrastructure operational requirement, not a replacement for logical backup. TLS except isolated synthetic loopback; encryption at rest, independently controlled keys, least privilege, approved region including backups. No silent fallback provider. Synthetic filesystem/memory are not accepted live or production preview; synthetic test substitutes may provide in-memory semantics only within test composition.

Required clock and error bindings in §7, authority verifier and source settings. Defaults below apply before valid scoped tightening. Effective settings are fully materialised, not partial objects; all numeric bounds positive safe integers except an explicitly disabled public mode. Deployment controls region, endpoints, resource handles and hard ceilings; Configuration may tighten within them, never widen. Allowance, retention and eligibility remain independent source policy. Settings revision invalid/stale fails closed; no permissive fallback. Default maintenance cadence reconcile 300 s, inventory 3600 s, checkpoint 86400 s, disposal 3600 s, relay ≤60 s when enabled.

| Setting | Type / default | Scope / constraints | Authority and activation |
|---|---|---|---|
| provider, dataRegion, roleBindings, ledgerBinding | Required approved provider and scoped descriptors | Installation; no implicit defaults | Locked deployment; readiness and migration gate |
| publicEnabled, publicBaseUrl | Boolean false; approved HTTPS origin required if true | Installation; public role and origin policy | Deployment; publication policy separately required |
| allowedContentTypes | Non-empty source allow-list | Consumer; validated media types | Source registration; absent refuses writes |
| signedUrlSeconds, stagingHours | 300 seconds, 24 hours | Installation ceilings 900 seconds and 24 hours; tighter scope allowed | Effective configuration; bound grants to earlier authority/deadline |
| maxObjectBytes, maxParts, minPartBytes | 5 GiB, 1,000, 5 MiB | Installation; provider lower limits prevail; approved maximum 5 TiB/10,000 parts only with qualified provider | Deployment and scoped tightening |
| maxActiveTransfers, maxScopeTransfers, maxBufferedBytes | 32, 4, 16 MiB per transfer | Installation and tenant/group; positive bounded integers | Deployment; fair scheduling and backpressure |
| controlTimeoutSeconds, noProgressSeconds, intentHours | 30, 60, 24 | Installation; positive, no longer than approved bounds | Deployment; affected in-flight work reconciled |
| maxPageSize, maintenanceBatchSize | 1,000, 100 | Installation; positive, bounded by these maxima by default | Scoped tightening |
| retryHorizonDays, maxAttempts, backoffMaxSeconds | 7, 10, 900 | Installation; retain until all outstanding effects/exposures resolved | Configuration; cannot shorten unresolved evidence window |
| backupIntervalHours, backupRetentionDays | 24, 30 | Installation; source constraints may require tighter policy or explicit hold; no unverified physical expiry | Approved policy; reconcile before activation |
| recoveryPointHours, recoveryTimeHours | 24, 8 | Installation target for qualified workload; stricter source requirement wins | Approved deployment; report actual achievement |
| quotaPolicy | Required effective allowance source binding | Exact applicable scopes; explicit unlimited only | Source authority; no local commercial edit |
| maxEvidenceBacklog, maxStagedBytes | 10,000 events; 20 GiB | Installation hard bounds subject to qualified capacity, fair scoped budget | Deployment; block affected admission before exhaustion |
| observationTtlSeconds, publicCacheMaxAgeSeconds | 60, 300 | Installation; scoped tightening; public caching only with approved residual exposure | Configuration/source policy |
| workspaceEnabled | Boolean false | Installation; required UI/theme/IAM when enabled | Deployment; no core dependency |
| maintenanceCadences | Durations as §5.4 | Installation; cannot exceed staging, evidence, retention or recovery safety bounds | Governed configuration and Scheduler |

Start by validating bindings, scope policy, clock, credentials, schema compatibility, resource limits and required evidence/maintenance ports; reconcile unfinished state and protect recovery before accepting writes. Report ready/degraded/unavailable/unknown separately for each role and operation mode; no readiness from process health alone. Stop new grants/admissions on shutdown, drain bounded work or persist pending/unknown state, release leases and provider resources; resume safely after restart. Upgrade uses backward-compatible versioned messages and migration, preserves operation IDs, restrictions and exclusions, rejects incompatible mixed writers and verifies rollback/recovery before activation. No deletion of authoritative bytes as a migration shortcut. Monitor counts/bytes, latency, failures, queue age, quota pressure, clock and checkpoint freshness, provider and ledger readiness; use qualified observations with source/region/scope and safe correlation. No resource IDs or raw credentials in public metrics. Installation operator manages provisioned capacity and physical maintenance; Storage owns scoped operation intervention.



## 7. Dependency and contribution bindings

### 7.1 Required live bindings

The exact provider-owned types remain authoritative. The projections below belong to Storage; a verified binding may be supplied by Storage's integration facet or a shared composition gateway, not a consumer's private implementation or a host domain workaround. Compatibility must be established before enabling live mode.

```ts
type ClockBinding = {
 now(): Instant
 addElapsed(instant: Instant, seconds: number): Instant
 compare(left: Instant, right: Instant): -1|0|1
 qualification(): Promise<TimeEvidence>
}
type AuthorityBinding = {
 // Verify supplied assertion, provenance, obligations, currentness/revocation and exact binding;
 // NOT an operation that obtains a new discretionary source decision.
 verify(fact: AuthorityFact, expected: { scope: Scope; action: Action;
  resource: Resource; purpose: string; at: Instant }): Promise<'current'|'denied'|'unavailable'>
 verifyEligibility(fact: Eligibility, expected: Pick<Eligibility,'resource'|'sourceRevision'|'size'|'sha256'|'contentType'|'stage'|'purpose'>): Promise<'current'|'denied'|'unavailable'>
 requiredAllowances(scope: Scope, policyRef: Ref, at: Instant): Promise<{ status:'current'; scopes: readonly AllowanceScope[]; revision: Revision; validUntil: Instant }|{ status:'unavailable'|'denied' }>
 verifyAllowance(fact: Allowance, expected: AllowanceScope): Promise<'current'|'denied'|'unavailable'>
 verifyDisposal(fact: DisposalInstruction, expected: Resource): Promise<'current'|'denied'|'unavailable'>
 verifyEvidence(ref: Ref, expected: { resource: Resource; action: Action; purpose: string }):
  Promise<'current'|'denied'|'unavailable'>
}
type ErrorDefinition = { inputCode: ErrorCode; code: `storage.${ErrorCode}`; category: SafeError['category'];
 messageKey: `storage.errors.${ErrorCode}`; retry: SafeError['retry']; severity: SafeError['severity'] }
type ErrorBinding = (request: { catalogue: { schemaVersion: 1; source: 'storage'; revision: string;
 definitions: readonly ErrorDefinition[] }; inputCode: ErrorCode;
 context: { outcome: SafeError['outcome']; retrySafe: boolean; correlation: ID;
 parameters?: readonly { name: string; value: string|number|boolean }[] };
 disclosure: { publicCode: boolean; publicParameters: boolean; publicOutcome: boolean;
 diagnostic: boolean; diagnosticCorrelation: boolean; diagnosticCause: false } }) => SafeError
type OperatorPermission = 'storage.health.read'|'storage.usage.read'|'storage.operations.read'|
 'storage.operations.reconcile'|'storage.recovery.read'|'storage.recovery.manage'|'storage.configuration.read'
type TaskKey = 'storage.reconcile'|'storage.inventory'|'storage.checkpoint'|'storage.disposal'|'storage.relay'
type TaskInvocation = { context: Context; occurrenceId: ID; attemptId: ID; fence: string;
 plannedAt: Instant; actualAt: Instant; deadline: Instant; cursor?: string; signal: AbortSignal }
type TaskResult = { status: 'completed'|'not-eligible'|'retryable-failure'|'permanent-failure'|'unknown';
 cursor?: string; evidenceRef?: Ref; code?: ErrorCode; processed: number; observedAt: Instant }
type TaskRegistration = { key: TaskKey; owner: 'storage'; handlerVersion: 1; intervalSeconds: number;
 run(invocation: TaskInvocation): Promise<TaskResult> }
type MaintenanceBinding = {
 verifyRegistration(input:{installationId:ID;key:TaskKey;handlerVersion:1;intervalSeconds:number}):
  Promise<{status:'current';registrationRef:Ref;revision:Revision;validUntil:Instant}|{status:'unknown'|'unavailable'}>
}
```

Clock v1.3 / compatibility 1: consume `ClockInstance.now/read/add/compare`; map elapsed seconds to `add(instant, {category:'elapsed',text:'PT…S'})` and validate instant result. Clock's read assurance is explicitly not-verified; obtain separate Infrastructure qualified time evidence from the public connection contract (installation, validUntil, reference). Do not represent the system clock as qualified. A stale, unknown or degraded qualification refuses grant/expiry/admission/commit and due-work effects; persist prior uncertainty.

Error Normalisation target compatibility 1: consume root `normaliseError(NormaliseRequest)` with source catalogue schema 1, definition per §8; map only recognised safe projection fields, not raw provider error text; preserve evidence-qualified outcome/retry. Minimal fallback is unclassified, safe correlation and current evidenced certainty. No effect inferred from normaliser failure.

**Scheduler compatibility 1 (general target, owner PR #4).** Use `SchedulerService.registerSchedule` and `HandlerDeclaration` from @nuxt-layers/scheduler/core via trusted composition, not BookingSchedulerFacet. For each of the five Storage task keys, construct Definition: owner storage; registrationKey and handlerName exact key; handlerVersion 1; sourceRef owner storage/type storage-task/id stable registered task ID, scope kind installation or tenant and group qualifier only in tenant scope; payload {}; rule {kind:'interval',everyMs:intervalSeconds*1000,anchor:start}; start qualified activation instant; policy uses approved bounded non-overlapping execution and coalesced missed work. Use stable operationKey per registration revision, current service permission scheduler.schedule.create; reconcile same key before retry. HandlerDeclaration contractVersion 1, allowedScopes both, closed empty-object payload schema and validation, replaySafety evidence-required, cancellationSupport true, timeout within qualified task budget. SourceCheck validates exact registration and current independently scoped workload authority; reconciliation verifies Storage-owned ledger for same occurrence/fence. Resolve Invocation to TaskInvocation with current Context and earliest deadline, signal, occurrenceId, attemptId, fence, plannedAt/actualAt; recover cursor from Storage ledger only. Map TaskResult.status unchanged and evidenceRef to scoped Scheduler Ref; no domain claim from completed attempt. MaintenanceBinding verifies current registration; startup may configure bindings and publish task registrations while not ready, but unattended affected live writes remain fenced until current registrations evidenced. No direct Temporal SDK or scheduling infrastructure. The host binds public services; Storage supplies task declaration/mapping.

**Trusted source facts.** IAM Integration target owner PR #31 supplies StorageAuthorityVerifierV2 validating exact source-provided Authorisation CallerAssertion/DecisionInput/Decision and Identity/Authentication standing. Only outcome allow and allowed true, verified exact original resource and scope, current expiry/source revisions, actor, purpose, assurance and obligations may qualify. Do not obtain discretionary decisions from inside Storage. Other owner verifiers validate opaque facts against their independent protected provenance, return denied/unavailable rather than pass if missing or stale. Workload authority is separately scoped, not persisted user session.

Subscription compatibility 1 owner PR #1 provides resolveStorageAllowance, commercial bytes and object limits only, exact agreement/beneficiary/scope/units and validity. Map verified complete current allowance to Allowance, never infer unlimited. The deployment/source policy supplies non-commercial and installation ceilings. AuthorityBinding.requiredAllowances verifies current policy and returns the entire required scope list; then verify every supplied allowance by exact scope, authority/revision, validity and current revocation. Reject missing, duplicated or unexpected scopes or stale policy. No callback into subscription to reserve physical bytes; Storage owns actual reservation. Explicit upper bounds from every applicable scope apply cumulatively.

Content Security target PR #1 supplies getEligibility source assessment projection, Media target PR #5 consumes Files v2. Source obtains exact material revision/digest/type/size and stage assessment, qualifies independent policy and source decision, then supplies Eligibility. Compare verified immutable bytes, exact source resource, revision, purpose, stage, scope and assessment reference against current fact. Source attests and validates approval for final publication/signed delivery; staging remains isolated pending assessment, not an ordinary disclosure. No direct content scanner call or reverse Media dependency.

Privacy target PR #2 and Legal Compliance PR #3: source maps current verified complete retention/disposition and exact Legal Compliance QualifiedConstraint to DisposalInstruction, preserve latest applicable revision, decision and evidence links. Clear only if positively current permitted/not-applicable and no active hold or conflicting restriction; otherwise held/unknown. notBefore is earliest justified time, deleteBy latest justified deadline; refuse before notBefore, signal missed deleteBy without inventing lawful erasure. Workflow target PR #1 uses TransportWorkflowFacet.getTransportOutcome with exact source/request/scope, target revision, consequential sha256-v1 digest, route/policy revisions and participants. Current approved, complete required stage proofs and Audit evidence, validity and unchanged intent qualify procedureRef. Source validates before effect; unknown blocks. No permission or hold bypass. See §11 for pinned owner candidate revisions.

**Configuration.** Resolve `resolveScopeEffective(caller,{context,keys,atomicRequired:true})` from Configuration. For each StorageSettings property except maintenanceCadences, declare key `storage.<property>`; each cadence is `storage.maintenanceCadences.<member>`. Source registration and locked deployment fields are not editable settings. Complete atomic answer only; map each effective entry value to declared type/unit and bounds, revision from answer, per-key provenance from source revision/reference (opaque scoped identifier), appliedAt from activation evidence, validUntil earliest qualified entry/policy expiry. Absent optional publicBaseUrl permitted only when publicEnabled=false; optional defaults only before explicit activation; unconfigured/unavailable/partial/stale or inconsistent revision fences affected work. Scoped values only tighten deployed ceilings; reject rather than clamp unsafe values. Source declaration authority and Config ownership remain independent; don't read private Configuration persistence. No new provider API.

### 7.2 Source-owned contribution contracts

```ts
type EventType = 'storage.transfer.accepted'|'storage.object.claimed'|'storage.object.restricted'|
 'storage.object.released'|'storage.object.removed'|'storage.disposal.changed'|'storage.integrity.failed'|
 'storage.usage.changed'|'storage.recovery.changed'|'storage.configuration.changed'
type StorageEvent = { schemaVersion: 1; eventId: ID; source: 'storage'; type: EventType;
 scope: Scope; actorRef: Ref; resourceRef: Ref; operationId: ID; occurredAt: Instant;
 committedAt: Instant; outcome: Certainty; correlationId: ID; sequence: Quantity;
 revision: Revision; checkpoint: Ref; commitmentEvidence: Ref; classification: string; purpose: string;
 sizeDelta?: string; objectDelta?: string; stage?: Stage; reason?: ErrorCode }
type EventAcknowledgement = { eventId: ID; checkpoint: Ref; recipient: string;
 outcome: 'accepted'|'duplicate'|'refused'|'unknown'; receiptRef?: Ref }
type Diagnostic = { schemaVersion: 1; eventId: ID; source: 'storage'; code: string;
 severity: 'info'|'warning'|'error'; time: Instant; correlationId: ID; operationId?: ID;
 scope: Scope; outcome: Certainty; durationMs?: number; count?: Quantity }
type MeasureId = 'live-bytes'|'live-objects'|'reserved-bytes'|'reserved-objects'|'uncertain-bytes'|
 'uncertain-objects'|'staged-bytes'|'backup-bytes'|'limit-utilisation'|'admission-refusals'|
 'transfer-count'|'transfer-bytes'|'transfer-duration'|'operation-count'|'operation-age'|
 'integrity-incidents'|'deletion-backlog'|'recovery-point'|'recovery-time'|'provider-readiness'
type Measurement = { measure: MeasureId; scope: Scope; region: ID; role?: Role; state?: State;
 from: Instant; until: Instant; observedAt: Instant; value: Quantity|number|HealthState|null;
 coverage: Coverage; revision: Revision }
type AuditFact = { schemaVersion: 1; eventId: ID; source: 'storage'; action: string;
 actor: Actor; scope: Scope; resourceRef: Ref; decisionRef: Ref; procedureRef?: Ref;
 outcome: Certainty; occurredAt: Instant; correlationId: ID; before?: State; after?: State; stage?: Stage }
interface Contributions {
 readEvents(c: Context, i: { recipient: string; after?: string; limit?: number }): Promise<Query<Page<StorageEvent>>>
 verifyCommitted(c: Context, i: { eventId: ID; checkpoint: Ref; commitmentEvidence: Ref }): Promise<Query<boolean>>
 acknowledgeEvents(c: Context, i: EventAcknowledgement & { command: Command }): Promise<Result<{ checkpoint: Ref }>>
 usageContribution(c: Context, q?: ScopeQuery): Promise<Query<Page<Measurement>>>
 diagnostics(c: Context, q?: ScopeQuery): Promise<Query<Page<Diagnostic>>>
 evidence(c: Context, q?: ScopeQuery): Promise<Query<Page<AuditFact>>>
 permissions: readonly OperatorPermission[]
 errorDefinitions: readonly SafeError['code'][]
 help: readonly ResourceContribution[]
 messages: readonly ResourceContribution[]
}
type ResourceContribution = { source: 'storage'; schemaVersion: 1; revision: Revision;
 id: string; locale: string; access: 'restricted'|'developer'; permission?: OperatorPermission;
 path: string }
```

Events and acknowledgements authenticate recipient, authorise exact scope, immutable event ID/commitment and checkpoint; acknowledge only valid durable accepted/duplicate recipient receipt; refusal/unknown preserves pending fact. Per-resource monotonic sequence, source checkpoint and opaque cursor; retries/replay retain event ID, do not duplicate a custody effect. Independent relay maps StorageEvent to Message Queue MqClaim (producer storage, exact scope, schemaVersion, eventType, committed/occurred times, commitment evidence, checkpoint, authorised payload/reference, classification and purpose); MqSourceClaimPort.verifyCommitted/checkpoint use Storage source facts and validated MqCustodyReceipt accepted/duplicate custody ID, never a speculative receipt. Map installation to installation scope without fabricated tenant/group and tenant to exact tenant plus group qualifier of the authorised source; unsupported scope refuses handoff. Relay is optional and not in the custody transaction. Transport receipt is not Audit receipt.

Logging target receives DiagnosticInput via submit/submitDurable using registered DiagnosticDefinition and approved retention/disclosure/preservation; no raw payload, names, paths, exception messages or arbitrary attributes. Logging pending/filtered/uncertain is not durable accepted. Audit target uses independently verified source claim/intake and receipt; required policy may demand independently obtained bound prior receipt. Storage captures durable source evidence before required protected effects, uses outbox with no synchronous Audit intake loop, and never calls Audit to store the same operation's attachment. Reporting consumes source declaration + aggregate page via approved Reporting SourceDeclaration/SourcePage, scope/filter/watermark; no cross-owner private tables. Storage supplies qualified observations, Reporting owns historical analytics. Optional Theme Manager presentation-only default SemanticPresentationTheme compatibility 1 and UI component compatibility 1 used only for workspace; host extends each public Nuxt layer once, consumes published semantic stylesheet through Theme Manager pipeline, and uses documented #components (UiButton, UiSelectMenu and other published generic primitives) with Storage-owned labels, states and protected actions; no managed-theme runtime repository or private theme provider; native Help and localisation contribution independently accessible without reverse package dependency. Observability and logging receive minimised safe observations, not operational control. Configured recipient failures do not undo custody; retained outbox bounded, block affected new operations before required evidence exhaustion.

Logging vocabulary (namespace `storage`): `binding.invalid` error, `provider.unavailable` error, `transfer.timeout` warning, `integrity.failed` error, `admission.refused` warning, `scope.denied` warning, `operation.unknown` warning, `reconcile.failed` error, `backup.overdue` warning, `recovery.blocked` error, `capacity.pressure` warning, `evidence.delivery-failed` error, `maintenance.completed` info. Emit on named condition/transition, aggregate routine repeated observations. Use canonical diagnostic schema with source, code, severity, qualified time, correlation, operation ID, permitted opaque scope, outcome and bounded duration/count; redact bytes, locator, tokens, headers, names and stack. Logging intake failure is independent, bounded local diagnostic signal; never recurse or undo custody.

Audit vocabulary (namespace `storage`): `access.denied`, `grant.issued`, `publication.changed`, `restriction.changed`, `disposal.requested`, `disposal.changed`, `integrity.failed`, `configuration.changed`, `reconciliation.intervened`, `recovery.requested`, `recovery.changed`, `export.authorised`. Capture exact actor/service, action, authorised opaque scope/resource, assurance, authority/procedure reference, qualified outcome, time, correlation and stable event ID; include material before/after state and stage for changes. Capture denied attempts safely without granting disclosure; capture significant protected read/delivery as required by source risk policy. Audit owns evidence custody and access. Required privileged publication, disposal, recovery, export or policy change needs durable source evidence before effect. Under governing risk policy, where independent receipt must precede an effect, the source procedure obtains it independently and supplies a validated bound receipt/approval fact to Storage; otherwise use durable source capture and pending delivery. Refuse when the required fact or durable capture is absent. Persist outcome even when receipt delivery fails; no false failure or invented receipt. Audit independently ingests Storage facts and owns its receipt; its attachment custody must never require Audit to ingest the same operation before it completes. No synchronous dependency on Audit, Reporting, Logging or Message Queue for byte custody. Source procedure orchestration cannot waive the source evidence requirement.

Reporting contribution exposes authorised technical measures: live bytes/objects, reserved/uncertain amounts, staging/backup usage, limit utilisation, admission refusals, transfer counts/bytes/duration, outstanding operations by state/age, integrity incidents, deletion-stage backlog, recovery point/time and provider readiness. Dimensions: installation, tenant, group, consumer, region, role, state and UTC observation period; no raw keys or identity detail. Source-owned usage current as of ledger revision, provider reconciliation hourly; report freshness/coverage and exclude unknown from totals rather than present zero. Reporting owns historical grouping/trends/export and applies current scope; Storage supplies paginated aggregate observations or authorised manifest export, not cross-domain search or private-table access. Search indexing of files, filenames or protected operational data is **Not Applicable — source owns discoverable business information**. Native exact-scope interrogation remains typed Storage queries. Do not cache access decisions, signed grants, quotas, protected bytes or mutable recovery state. Optional bounded health/usage display cache only for qualified observations (maximum 60 seconds, scope/policy-bound, invalidated on change; never used for admission); no Caching dependency required. Public caching is restricted to owner-approved immutable published objects and configured expiry/purge rules.



## 8. Protected HTTP transport, permissions and errors

Only optional workspace transport registers these routes. Source-owned file endpoints use the Files operation and preserve all prerequisites; no general raw-key HTTP API. Authenticate and resolve Context server-side via operatorResolver, never accept body authority. Scope selection is a request hint resolved and checked by IAM; installation/tenant scope must be explicit. JSON request body ≤64 KiB; unknown fields rejected. Query for paginated endpoints maps state/type/from/until/consumer/after/limit to ScopeQuery (limit decimal integer). Path `:id` is an opaque ID. Transport command fields use the typed inputs below excluding `id` from body and `command.idempotencyKey` from body; take it from mandatory Idempotency-Key header; body command contains sourceRef and expectedRevision. For preview body RecoveryPlan scope must exactly equal resolved context. All command bodies have JSON content type; CSRF/origin checks; no mutation GET. No route or API Gateway may bypass required procedure. Never expose protected provider configuration or credentials.

| Method/path | Operation | Permission | Request | Response value |
|---|---|---|---|---|
| GET /api/storage/disposals/:id | disposalStatus | storage.recovery.read | path id | Protection |
| GET /api/storage/usage | usage | storage.usage.read | ScopeQuery | Usage |
| GET /api/storage/operations/:id | operationStatus | storage.operations.read | path id | Receipt |
| GET /api/storage/operations | listOperations | storage.operations.read | ScopeQuery | Page<Receipt> |
| POST /api/storage/operations/:id/reconcile | reconcile | storage.operations.reconcile | reason, command | Receipt |
| GET /api/storage/health | health | storage.health.read | resolved context | Health |
| GET /api/storage/protection | protectionStatus | storage.recovery.read | ScopeQuery | Page<Protection> |
| POST /api/storage/recovery/preview | previewRecovery | storage.recovery.manage | RecoveryPlan | RecoveryPreview |
| POST /api/storage/recovery | startRecovery | storage.recovery.manage | planId, approvalRef, command | RecoveryStatus |
| GET /api/storage/recovery/:id | recoveryStatus | storage.recovery.read | path id | RecoveryStatus |
| POST /api/storage/recovery/:id/cancel | cancelRecovery | storage.recovery.manage | reason, command | RecoveryStatus |
| POST /api/storage/recovery/:id/release | releaseRecovery | storage.recovery.manage | sourceReplayEvidence, approvalRef, command | RecoveryStatus |
| GET /api/storage/configuration | effectiveConfiguration | storage.configuration.read | resolved context | EffectiveConfiguration |

JSON success is the full Query or Result discriminated envelope, with identical data and no content streams. Confirmed 200, accepted/pending 202 with Location /api/storage/operations/{operationId}; tracked unknown 202, otherwise 503 with same qualified unknown receipt. Refusal uses application/problem+json (RFC 9457) with type, title, status, code, messageKey, correlationId, retry and outcome; optional safe receipt only if authorised. Invalid 400, unauthenticated 401, forbidden 403 or concealed 404; conflict 409, expiry 410 where disclosure allowed, limit 413, rate 429 (Retry-After where known), dependencies 503, internal 500, unsupported method 405. No secret-bearing response caching; apply no-store. Transport errors do not determine provider effect. Every operation has separate current action/resource authority, no all-operator privilege. Source-owned routes are not newly registered.

| Permission | Purpose / action | Resource and scope | Authority / constraints |
|---|---|---|---|
| storage.health.read | Read technical readiness | Explicit installation or tenant scope | No business content, no unrestricted tenant listing |
| storage.usage.read | Inspect usage/allowance | Authorised scope and descendants only by explicit grants | No entitlement edit |
| storage.operations.read | Inspect operation/status | Exact permitted scope | Safe technical IDs only |
| storage.operations.reconcile | Reconcile operation | Exact operation/scope | Fresh privileged authority, expected revision, reason |
| storage.recovery.read | Inspect protection/disposal/recovery | Exact scope/checkpoint | No bytes or secret locations |
| storage.recovery.manage | Preview/start/cancel/release recovery or authorised operator export | Exact scope/plan/target | Phishing-resistant assurance, recent authentication, explicit impact confirmation and required procedure |
| storage.configuration.read | Read effective redacted configuration | Explicit installation/scope | No secrets; modification via Configuration or infrastructure authority |



### 8.1 Error catalogue

Source definitions use Error Normalisation's catalogue schema 1, canonical categories and safe message references. Preserve existing input code meanings, including reserved codes where now applicable: inputCode is the short code below, stable normalised code is `storage.<code>`, messageKey is `storage.errors.<code>`; map accepted/pending effects to a separate operation receipt and map error outcomes only to canonical rejected, failed, cancelled, timed_out, uncertain, unknown, not_committed or committed as evidenced. Severity is warning for input/authority/conflict/throttle and error for dependency/integrity/unclassified failures; retry is no, conditional or unknown according to certainty and safe replay.  Use no parameters except validated limit/count or safe operation reference where necessary. All errors have correlation, category, certainty and retry advice; sensitive causes remain internal. Unknown/malformed dependency errors map to a safe unclassified error; never infer effect from an exception or HTTP status.

| Code | Meaning / category | Outcome and retry | Message reference / disclosure |
|---|---|---|---|
| not-configured, adapter-refused | unavailable; incompatible configuration | Refused; correct binding | Configuration unavailable |
| unauthenticated | unauthenticated; missing valid identity | Refused; authenticate | Sign-in required |
| not-authorised, tenant-mismatch | forbidden; invalid source/scope/action | Refused; current authority required | Conceal protected object existence |
| region-not-honoured | forbidden; residency unmet | Refused; approved binding required | No provider/location secrets |
| validation-failed | invalid; malformed facts, cursor, type, range or manifest | Refused; correct input | Safe field/limit only |
| checksum-mismatch | invalid; observed bytes differ | Refused after verified cleanup or pending cleanup | Integrity mismatch; no digest from another scope |
| not-found | not_found; absent or concealed | Refused; no automatic retry | Uniform missing message |
| already-exists, conflict | conflict; duplicate incompatible intent or revision | Refused; query original/reload | No other scope details |
| expired | conflict; grant/intent expired | Refused or pending cleanup; reauthorise | Safe expiry guidance |
| quota-exceeded | conflict; effective allowance exhausted | Refused; release or authorised allowance change | Own scope limit only |
| limit-exceeded | invalid; hard size or work bound | Refused; reduce work | Safe effective bound |
| rate-limited | throttled; temporary capacity or concurrency limit | Refused; conditional retry after indicated delay | Safe effective bound |
| constraint-blocked | forbidden; hold, restriction, eligibility or procedure unmet | Refused; source resolves | No private policy details |
| evidence-unavailable, authority-unavailable, clock-unavailable, ledger-unavailable, provider-unavailable | unavailable; required dependency unavailable | Refused before effect, otherwise pending/unknown; reconcile | Named safe dependency class only |
| outcome-unknown | unavailable; effect unresolved | Unknown/pending; reconcile existing ID | Safe next action |
| recovery-blocked | conflict; restore exclusion unresolved | Refused or pending; resolve evidence | Safe next action |
| integrity-failed | internal; committed custody inconsistent | Restricted; investigate, no blind retry | Safe incident reference |
| unclassified | unclassified; unexpected failure | Qualified uncertainty; reconcile | Generic safe fallback |



## 9. Optional operator workspace

No business file manager or provider console. Optional Vue components are available only with compatible Theme Manager/UI and authorised transport. Each is independently embeddable; default shell route /storage (host may relocate via routeBase); no new host-owned screens or access decisions. Shared props and events:
```ts
type WorkspaceProps = { routeBase?: string; scope: Pick<Scope,'installationId'|'contextKind'|'dataRegion'> &
 { tenantId?: ID; groupId?: ID; consumer?: string }; active: boolean }
type WorkspaceEvents = { refresh: []; 'operation-selected': [id: ID];
 'scope-invalidated': []; 'help-requested': [context: string] }
type WorkspaceSlots = { actions?: (props: { busy: boolean; refresh(): void }) => unknown;
 empty?: (props: { messageKey: string }) => unknown }
```
Vue props/events/slots above apply to every component; slots add content but cannot override access checks, errors or destructive confirmations. No default slot bypass. Components fetch authorised data by typed transport, not direct provider calls; clear stale content, cancel queries and reauthorise on scope change. Disabled/inactive workspace yields no calls. Default route mapping:

| Screen / default route | Purpose, presentation and interactions | Public operations and permission | Help context / message family |
|---|---|---|---|
| StorageOverview /storage | Ready/degraded role indicators, capacity and checkpoint age, pending work; navigate to details, refresh qualified observations | health, usage; health.read, usage.read individually | storage.overview / storage.screens.overview.* |
| StorageUsage /storage/usage | Live/reserved/uncertain/staged/backup bytes and objects, effective limit/revision, freshness and pressure; scope/time filters, Reporting trends separately labelled; no allowance edit | usage; usage.read | storage.usage / storage.screens.usage.* |
| StorageOperationsView /storage/operations | Paged operation list, state/time/source filters, safe ID, stage, retry eligibility, qualified result; select detail, reason and guarded reconcile | listOperations, operationStatus, reconcile; operations.read/reconcile | storage.operations / storage.screens.operations.* |
| StorageRecovery /storage/recovery | Checkpoint, stage status, remaining exposure, exclusions, RPO/RTO; preview exact isolated target and impact, confirm/start/cancel/release with progress and evidence | protectionStatus, disposalStatus, previewRecovery, startRecovery, recoveryStatus, cancelRecovery, releaseRecovery; recovery.read/manage | storage.recovery / storage.screens.recovery.* |
| StorageConfiguration /storage/configuration | Redacted effective settings, revision, provenance, binding/lifecycle and rotation status; link to authorised Configuration/Infrastructure owner, no secret edit | effectiveConfiguration, health; configuration.read/health.read | storage.configuration / storage.screens.configuration.* |
| StorageActivity /storage/activity | Filter safe operation and diagnostic/audit references; independent source permissions for Logging/Audit links or embedded authorised views; unavailable source clearly labelled | listOperations, operationStatus and optional source public queries; operations.read plus respective source permissions | storage.evidence / storage.screens.evidence.* |


Root StorageWorkspace composes these six screens and one permission-aware sidebar entry. Loading, empty, stale, partial, unavailable, degraded and unknown states explicitly labelled with observed time; no optimistic irreversible actions. Destructive/recovery confirms exact impact, reason, authority, expected revision and approval; pending until verified. Shared semantic tokens, responsive table/card reflow, keyboard/touch, focus, announcements, WCAG 2.2 AA; no colour-only status, theme override or raw bytes/URLs. Help and i18n native owner contribution:

Native help owned by Storage in root `help/`, contributed via versioned source-scoped descriptors under ADR-0011/0022. Initial en-GB topics: `storage.overview` custody/availability; `storage.usage` limits and uncertainty; `storage.operations` transfer, cancellation, retries and reconciliation; `storage.recovery` disposal stages, holds, residual links and isolated restore; `storage.configuration` binding, scope and safe changes; `storage.evidence` distinction between logs, audit and provider outcomes; `storage.consumer` source integration, signing, claim, immutable refs, failed source commit, errors and migration. First six restricted to corresponding workspace permissions; consumer guidance for authorised developers, no sensitive provider details; safe transfer/error guidance can be reused by source screens without revealing operational information. Provide contextual links at each screen/action/error and root CONTRACT.md with full typed operations, scope, lifecycle, ports, configuration, supported modes, examples and safe failure/uncertainty semantics. Help resolution is optional, not a runtime gate.

Own initial complete en-GB message catalogue in root `i18n/` under `storage`. `storage.errors.<code>` for each §8.1 code; `storage.screens.<screen>.<field/action/state>` covers every listed field, label, control, confirmation, validation, feedback, unavailable/loading/empty/unknown state and accessibility name; `storage.states.<state>` for all §5 states and qualified outcomes; `storage.metrics.<measure>` for all §7 measures; `storage.help.<context>` for topic labels. Approved parameters: non-negative byte/count/duration integers, UTC instant, safe operation reference, validated scope display label from authorised source, bounded limit and state enum; no interpolated provider messages or secrets. Use host-selected locale, en-GB fallback and standard locale formatting for dates, units and numbers, support direction/layout changes, validate placeholders and safe text overrides. User filenames/content translation **Not Applicable — source-owned content; Storage neither translates nor edits bytes**. Localisation coordinates translations when selected; native resources remain versioned and owner-maintained, independently consumable without Help or Localisation.



## 10. Security, privacy and compatibility

Use TLS and approved provider encryption at rest, scoped separate credentials, independently controlled backup/key custody and credential rotation. Synthetic loopback HTTP only in explicitly isolated Desktop development under Infrastructure contract; no real personal data. Guard SSRF and redirects by host-approved endpoints; no client-provided URL; restrict CORS to approved origins/methods/headers, no browser credentials, no arbitrary metadata or executable inline content by default. Treat bytes as opaque untrusted data. Owner determines content type/eligibility; Storage validates declared type, digest and size, not safety. Prevent header injection, traversal, replay, confused deputy, timing/size inference and resource exhaustion. Use bounded range requests and safe attachment disposition where required. Never serve quarantined/staged/unknown bytes as committed.

Apply Security and Privacy Standards, ADR-0014 provider assurance, ADR-0017 delegated tenant control, ADR-0018 procedures and ADR-0022 derived-query rules. Maintain storage register for object and relational stores, provider/backup copies, caches and any client mechanisms; Storage introduces no cookies or browser persistence. UK GDPR and Data Protection Act 2018 as amended apply where relevant: source/controller establishes lawful purpose, rights, retention and transfer safeguards; Storage supplies scoped custody, restriction, export, deletion and qualified recovery evidence. No fixed legal retention inferred from the 30-day technical default. Use risk-appropriate encryption and data minimisation, source-authorised erasure/hold coordination, region including backups and restricted access. ISO/IEC 27040:2024, ISO/IEC 27001:2022/27002:2022, ISO/IEC 27017:2026 and 27018:2025 where cloud/PII applies, NIST SP 800-209 (final) and 800-88 Rev.2, NIST 800-53 Rev.5, NCSC cloud principles, ICO security guidance, CSA CCM 4.1 and OWASP ASVS 5 baseline L2/L3 for applicable higher risk guide controls and evidence, not certification claims. RFC 9110/9111 govern HTTP and caching; WCAG 2.2 AA applies to presentation. Use the governing Resources references and reviewed applicable revisions; provider-independent sanitisation claims require actual evidence, not logical DELETE alone.


Existing v1 contract remains at [previous development revision](https://github.com/nuxt-layers/storage/blob/6ea3571cead54101dd29448a7cc37dc22fdb9e56/CONTRACT.md). v2 is intentionally separately versioned because v1 lacked durable quota, restriction, exact decisions and qualified effect results. No existing code, exports or stored data changed here. Existing consumers must pin their prior working revision until migrated, not receive a silent v2 replacement. The target keeps operation names and source-owned file records, but signatures, scope, results, admission, claim and disposal semantics require an explicit migration; never emulate old unsecured behaviour by bypassing controls. Reporting PR #2 binds ReportingFilesV2 without collapsing uncertain results. Existing legacy StoragePort remains for pinned development; switch only after independent verification. Preserve logical references for verified same-installation custody migration; inventory old keys, verify bytes, map refs and source records, fence writes, backfill authority/allowance/ledger, reconcile exclusions and grants; no deletion or redirect before explicit approved cutover. Legacy configuration is not sufficient live v2; migration requires independently qualified resource bindings. Compatible additive revisions preserve results, accepted input and error vocabulary; breaking changes require separately versioned owner-approved review and consumer migration. No downgrade of security or pending effect handling.

## 11. Dependency reconciliation register

The following coordinated target contract reviews identify accepted owner contracts at their merge commits, except the explicitly pending optional theme facet. These are documentation baselines, not released provider implementations. Architecture [#215](https://github.com/nuxt-layers/architecture/pull/215) at `54e6813dd921bc928ae511e2ebec48e6829593bc` clarifies source facts, admission ownership, compatibility, scheduler binding and lost-response reconciliation. Architecture was accepted before the dependent owner-side changes. All listed owner changes except Theme Manager #50 are merged; Storage remains subject to its own review. No runtime acceptance is presumed. Primary contracts remain independently readable; no private implementation inspection.

| Relationship | Authoritative target and disposition |
|---|---|
| Clock / Infrastructure | Clock compatibility 1, v1.3 now/add/compare; separate scoped qualification from Infrastructure; four object roles, owner PostgreSQL, independent protection. No operational acceptance inferred. |
| Error Normalisation | Compatibility 1 normaliseError with source catalogue schema 1; safe evidenced mapping §7. |
| Scheduler | [scheduler #4](https://github.com/nuxt-layers/scheduler/pull/4) — `6fdab8ab9358d27ce79b95910d1a029bcf89f337`: general installation/tenant registration, exact handler and result mapping §7. |
| IAM suite | [iam-integration #31](https://github.com/nuxt-layers/iam-integration/pull/31) — `e2dcb6eb652a1c39b5b516edab3868090c027ad1`: target trusted verifier, exact current source decision/standing and scoped workload. Legacy suite remains unchanged. |
| Configuration | Current resolveScopeEffective atomic settings contract, precise key/revision mapping §7. |
| Subscription | [subscription #1](https://github.com/nuxt-layers/subscription/pull/1) — `0b228e912eeaefabd27f43ba1e12d33a74f12c80`: exact commercial allowance fact; installation/source ceilings separate, Storage admission authoritative. |
| Privacy / Legal Compliance | [privacy #2](https://github.com/nuxt-layers/privacy/pull/2) — `785c9bb863d8fdddd2a7acc25b0204aa835f0a66`; [legal-compliance #3](https://github.com/nuxt-layers/legal-compliance/pull/3) — `6cafa29e4119e5b20906d254cf909cb6b01a5c85`: qualified disposition, hold, effect and copy-stage reconciliation. |
| Workflow | [workflow #1](https://github.com/nuxt-layers/workflow/pull/1) — `089a4d075ecb7a602424478f7f5e863d39f0abce`: precise current procedure qualification via general transport facet. |
| Content Security / Media | [content-security #1](https://github.com/nuxt-layers/content-security/pull/1) — `e4ffc9d64ee5180496d175f3870a0b365c9272ce`; [media #5](https://github.com/nuxt-layers/media/pull/5) — `f5361f45b9bfc210d72dffc0add1e5a0350dfa60`: exact source assessment and v2 file consumption, no duplicated physical reservation. Bounded facets, not whole artefact contracts. |
| Reporting | [reporting #2](https://github.com/nuxt-layers/reporting/pull/2) — `091167f63b50a97033f5e0541c52e999ec24c651`: additive explicit Files v2 adapter, no uncertain effect collapse. Existing source projection mapping §7. |
| Audit / Message Queue / Logging | Public source-fact, claim, custody, checkpoint and diagnostic intake contracts; §7 maps stable identity, exact scope and qualified recipient outcome. Recipient selection independent, no synchronous cycle. |
| Theme Manager / UI | [Theme Manager #50](https://github.com/nuxt-layers/theme-manager/pull/50) `752f2f2aa70f702269f14514d43922a9b1c66710` (reviewed candidate; not merged because required `quality` check is missing), SemanticPresentationTheme compatibility 1; [UI #14](https://github.com/nuxt-layers/ui/pull/14) `3855d57701297734359c35ec94e9e8b8e4d1467d`, bounded component compatibility 1. Optional default-theme presentation only; no managed-theme private ports. |
| Observability / Help / Localisation | Native source contributions independently consumable; no required reverse package dependency. Provider-specific optional recipient integration must be independently accepted if selected, not a precondition to Files. |
| Publisher / Integrations | Existing owner contracts retain own records; optional external connector and source ownership, no mandatory callback or package dependency. |

Independent implementation and mocking may proceed against these coordinated target definitions with synthetic qualified ports. Real activation requires accepted provider revisions and later G2–G4 evidence. The optional workspace must not activate until the Theme Manager facet is accepted and independently verified. Neither merged documentation nor an accepted provider contract establishes operational readiness. Incompatible consumer signatures remain pinned until explicitly migrated and independently verified. No additional provider package dependency is introduced for source facts or independent sinks.

## 12. Acceptance and independent verification

The following target conditions derive from the design; no current implementation acceptance claimed. Mocks and production must agree on all visible behaviours, including exact scope, current facts, positive/negative/unknown results, state, revision, idempotency, limits, cancellation, lifecycle, evidence and recovery. A synthetic provider must represent delayed/uncertain effects and reject real credentials; no fake production security bypass. Independently exercise source commit/release, private/public transfers, range, multipart/replay, explicit allowance and disposal, source-owned business refs, operator transport and hidden routes when disabled. Verify no source private import, configurable instance ownership, mandatory port rejection and all provider bounds.

| Gate | Outcome / requirement reference | Acceptance condition |
|---|---|---|
| G2 | Complete encapsulated public surface (§1–9) | Root contract alone supports every typed operation, intended HTTP mapping, error, permission, setting, lifecycle, contribution and enabled/disabled workspace mode; manifest/schema, storage register, migrations and implementation match; no consumer private access or undocumented host adapter |
| G3 | Independent custody and source commit (§5) | Direct, signed and multipart transfer of empty, small and multipart files verifies exact size/SHA-256; only confirmed immutable refs are delivered; failed source commit releases explicitly; copy/replacement preserves old ref until owner disposal; range and cancellation are qualified |
| G3 | Integrity and signed exposure (STO-04) | Wrong size/digest/type, changed part, replay, expired grant, forged scope and unapproved public placement cannot expose committed bytes; grant expiry and residual public/private exposure are accurately reported; no ETag-only verification |
| G3 | Concurrent quota and isolation (STO-02) | At a 100 MiB/10-object effective limit, simultaneous 60 MiB admissions cannot both succeed; multiple workers and overlapping scope limits preserve exact accounting through claim, abort, timeout and restart; reduced/unknown allowance blocks new affected writes, not valid reads |
| G3 | Authority and procedures (§2/8) | Personal, organisational, public, tenant and installation contexts; unrelated/parent tenant, revoked membership, forged decision, direct API invocation and privileged stale assurance cannot disclose or alter protected information; authorised cross-tenant copy checks both scopes and residency; no implicit privilege inheritance |
| G3 | Durable effects and failure (STO-05) | Inject interruption before/after provider write and ledger commit, duplicate commands/parts/events, lost response, expired lease, provider/ledger/Clock/IAM outage; same intent reconciles without duplicate custody or release of uncertain capacity; confirmed/pending/unknown/refused remain truthful |
| G3 | Recovery and disposal (STO-03/07) | Restrict, delete, track live/staged/replica/cache/grant/backup stages independently; held objects not erased; restore from independent checkpoint to isolated target, replay current exclusions, verify digests and quotas, never re-expose deleted or unresolved data; measure actual recovery point/time |
| G3 | Infrastructure and provider (ST-01/ST-02) | Real scoped four-role S3 and owner PostgreSQL; verify least privilege, cross-bucket denial, lifecycle, signing, cross-role copy and independent recovery; operator-owned physical snapshot/restore and source logical reconciliation separately evidenced; invalid role/region/provider refuses without fallback |
| G3 | Diagnostics, evidence and reporting (§7) | Required evidence durable before protected effect; sink/transport failures do not invent receipts; duplicate/out-of-order replay yields same source facts; safe logs/metrics, scoped aggregation and unknown freshness; no content, secret or raw locator leakage |
| G3 | Capacity and reliability (§5/6) | On qualified provider, 32 concurrent 10 MiB streams across at least eight scopes, max four per scope, bounded 16 MiB buffering per active transfer, no quota/isolation failure; control operations p95 ≤ 2 s excluding stream/long work, healthy scoped metadata query p95 ≤ 500 ms for 100 rows over 100,000 records; throughput at least 80% of measured direct-provider baseline for sequential 100 MiB stream under equivalent network and integrity workload; saturate bounds with safe throttling and no unbounded queue; record environment and actual provider limits |
| G3 | Portability and evolution | Authorised manifest round trip, checksum mismatch, partial import and source/destination mapping; compatible upgrade preserves objects, restrictions, idempotency and pending state; incompatible schema fails closed; no secret export |
| G3 | Optional presentation, help and messages | Disabled workspace leaves core usable; enabled workspace executes real operations and all six journeys with permission-aware controls, scope clearing, stale/partial/unknown feedback, keyboard/touch, responsive and assistive technology, WCAG 2.2 AA; en-GB messages and context help complete, fallback and parameters safe |
| G4 | Integrated source journeys | Compose real source, IAM, configuration, clock, evidence, maintenance and selected messaging/reporting through actual contracts; authorised upload/claim/business commit/read, failed business commit/disposal, publication and recovery end-to-end; source owns metadata and permissions; no host duplication; applicable 50-line composition ceiling measured |
| G4 | Coordinated installation recovery | Exact accepted provider revisions and protected independent checkpoint; coordinate ledger, object store, source records, authority and exclusions, verify source-visible restored references and no resurrection; applicable infrastructure/installation gates and operating modes accepted separately |


The toolchain.json records the approved target baseline (Node 26.14.0, Corepack 0.36.0, pnpm 12.25.1, Nuxt 4.7.1). The root development manifest and generated lockfile now use the selected direct framework and TypeScript versions and pnpm 12.25.1; the existing runtime engine declaration, AWS dependencies and legacy exports remain unchanged. The frozen lockfile passes pnpm lockfile-only and supply-chain policy validation. Nuxt resolves Nitro 2.14.0 and Vite 8.4.5; the latter differs from catalogue Vite 8.4.4. Do not force a framework-managed version or treat this as verified compatibility: reconcile against the accepted catalogue and verify using the selected Node and Corepack before implementation acceptance. No tests or builds have been run. Before G2–G4 record exact provider versions and contract compatibility evidence; validate declarations against architecture schemas; update package exports, owner migrations/register, toolchain/lockfile, resources and evidence on the authorised implementation branch. Never claim implementation gates from this documentation PR alone.


## Privacy protected result custody binding (target, additive)

The file-placement, file-delivery and file-deletion interfaces provide this scoped projection of Files v2 put/get/remove/disposalStatus/operationStatus. Bind registered consumer 'privacy', actual installation/tenant/group, approved data region, allowance, source authority and exact release ref. Placement supplies immutable digest, media type, byte count and stable key; verify streamed bytes and metadata before committed custody. Return the actual Storage object ref/revision only after verified commitment; unknown remains unknown and repeats reconcile by same command or source command identity lookup. Delivery is protected get, no public URL, signed/public visibility or arbitrary object ref; recheck Privacy recipient authority and current release/expiry before and during streaming. The returned manifest is the exact immutable source release manifest verified against byte facts, not Storage's own migration manifest. Disposition requires current exact source instruction, qualified no-conflicting-hold decision and legal reservation/fence where applicable; map Storage Protection stages/exposure and qualified evidence separately to CopyStatus for every covered copy. Only actual confirmed copy removal is completed; restricted/deleting/pending/unknown, backups and subprocessors remain separately reported. The operation reference and dispositionStatus retain stable identity after uncertain effect. Logical removal alone never proves physical sanitisation or third-party erasure. No new custody or metadata registry; old StorageService v1 remains unchanged.

The following structural types are owned by this provider's public contract and need no reverse dependency on Privacy. Bind the declared facet to Privacy's matching consumer port. No context field is a credential: re-establish and check registered caller/workload, precise purpose, scope, resource, revision and expiry at the provider boundary. Reference revision is source-owned and opaque; UTC time is canonical. A verified result establishes only the observed provider fact (including verified negative states); expired, incomplete or contradictory results cannot support positive downstream use. All proposed exports are target specifications and do not claim implementation, operational acceptance or release. Existing legacy signatures and compatibility versions remain unchanged; select this additive v2 target facet explicitly; no alternate production fallback. The Privacy owner candidate publishes PrivacyStoragePortV2 as this exact type.

```ts
export namespace PrivacyBinding {
  export type Identifier = string
  export type Instant = string
  export type Scope = { installationId: Identifier; kind: 'installation' }
    | { installationId: Identifier; kind: 'tenant'; tenantId: Identifier; ownerGroupId: Identifier }
  export type SourceRef = { owner: string; type: string; id: Identifier; scope: Scope; revision?: string }
  export type Authority = { scope: Scope; controller: SourceRef; actor: SourceRef;
    purpose: string; assurance?: SourceRef; correlationId: Identifier; deadline: Instant;
    kind: 'person'|'representative'|'guest'|'workload'|'public-intake'; proof?: SourceRef }
  export type ExternalResult<T> = { status:'verified'; value:T; source:SourceRef;
    observedAt:Instant; validUntil:Instant; revision:string } |
    { status:'refused'|'unknown'|'unavailable'; code:string }
  export type CopyKind = 'live'|'replica'|'index'|'cache'|'backup'|'processor'
  export type CoverageState = 'verified'|'declared'|'missing'|'stale'
  export type Coverage = { owner: SourceRef; activityRef: SourceRef; categories: readonly string[];
    copyKinds: readonly CopyKind[]; state: CoverageState; observedAt: Instant;
    sourceRevision?: string; omissions: readonly string[] }
  export type Format = 'json'|'csv'|'human-readable'
  export type Manifest = { sources: readonly SourceRef[]; categories: readonly string[];
    format: Format; digest: string; version: 1; coverage: readonly Coverage[] }
  export type TaskState = 'pending'|'dispatched'|'acknowledged'|'executing'|'completed'|'not-held'|
    'refused'|'restricted'|'failed'|'unknown'|'cancelled'
  export type CopyStatus = { kind: CopyKind; target: SourceRef; state: TaskState;
    evidenceRefs: readonly SourceRef[]; nextReviewAt?: Instant }
  export type Download = { body: AsyncIterable<Uint8Array>; contentType: string;
    contentLength?: number; expiresAt: Instant; manifest: Manifest }
  export interface PrivacyStoragePort {
    place(c:Authority, x:{key:string; release:SourceRef; body:AsyncIterable<Uint8Array>; manifest:Manifest; contentType:string; byteLength:number}):Promise<ExternalResult<{artefact:SourceRef}>>
    deliver(c:Authority, artefact:SourceRef):Promise<ExternalResult<Download>>
    dispose(c:Authority, x:{key:string; artefact:SourceRef; instruction:SourceRef}):Promise<ExternalResult<{operation:SourceRef; copies:readonly CopyStatus[]}>>
    dispositionStatus(c:Authority, operation:SourceRef):Promise<ExternalResult<{operation:SourceRef; copies:readonly CopyStatus[]}>>
  }
}
```

The composed provider exposes the matching PrivacyBinding interface via its server-only `privacy` facet (or typed binding adapter for direct-source composition). Only authorised registered owner operations are admitted. Provider-specific data and receipts remain provider-owned; mapping must preserve all negative and uncertain outcomes. Independent substitutes assert exact reference/scope/identity, refusal, stale/unknown evidence and idempotency where applicable; production activation requires accepted compatible implementation and evidence.

## Source inspection and Content Security v1 (additive target)

The source retains its existing independent StorageEligibilityFacet projection and Files eligibility. Source-controlled inspection grant opens exact immutable protected bytes using authorised storageFor(consumer).get(context,{ref}) or protected source stream, matching revision/digest/size/type and expiry, no arbitrary URL or public delivery. Source implements Content Security SourceInspectionPort.open/release against the actual source grant and separately revokes expired/cancelled grants; release result confirms only qualified disposition of that grant, not permanent custody deletion or external erasure. Storage does not import or invoke Content Security and no new storage API, dependency or provider protocol is introduced. Source rechecks independent eligibility before public claim, signed delivery or disclosure.


## Process source cooperation facet (target compatibility 1)

These are additive, server-only, compatibility-1 target projections of this owner's existing public service, not a replacement contract, new runtime dependency on Process, new HTTP route, new permission, alternative owner, or claim of implementation. The source's context and reference types are structural projections; a recipient validates them, does not trust request values or widen scope. The source event identifies the registered workload and current actor/authority independently; authenticate the invoking workload, re-establish current authority, deadline and purpose, validate the exact source, subject, scope, revision and allowed operation using owner-public bindings. Source Scope remains the actual source scope; provider-owned references use their actual context and a separately qualified association to the source; do not fabricate a tenant/group, elevate personal use to installation, or assume scope from identity, a UUID, role, membership or reference. Tenant-wide uses the exact independently verified tenant and authority anchor only; personal uses the permanent group and its actual tenant or null. An optional mode unsupported in the actual scope refuses; mandatory unavailable operations fail closed. Scope, revision, observedAt, validUntil and provenance on verified query results reflect independently qualified current facts; partial, stale, denied or unrepresentable facts do not become confirmed. Safe codes only; no sensitive data or protected existence in refusal. Command UUID is stable, exact input and source fingerprint; same identity and content reconciles original result, conflicting identity refuses, unknown is reconciled before any repeat. Provider implementation owns this projection and native mapping; host only supplies composed owner projection, never access, retry, data or business mappings.

The following projection is supplied by the owner through its composed service, retaining the native target's operations and behaviour.

```ts
export type ProcessSourceScope =
  | { installationId: string; kind: 'installation' }
  | { installationId: string; kind: 'tenant'; tenantId: string }
  | { installationId: string; kind: 'group'; tenantId: string; groupId: string }
  | { installationId: string; kind: 'personal'; tenantId: string | null; groupId: string }
export type ProcessSourceRef = { owner: string; type: string; id: string; scope: ProcessSourceScope; revision?: string }
export type ProcessBindingCall<E> = { event: E; scope: ProcessSourceScope; purpose: string; correlationId: string; deadline: string; signal?: AbortSignal }
export type ProcessQualification<T> =
  | { status: 'verified'; value: T; scope: ProcessSourceScope; source: ProcessSourceRef; revision: string; observedAt: string; validUntil: string }
  | { status: 'refused' | 'unavailable' | 'unknown'; code: string }
export type ProcessBindingCommand = { commandId: string; expectedRevision?: string; source: ProcessSourceRef }
export type ProcessBindingReceipt<T> =
  | { status: 'committed'; value: T; receipt: ProcessSourceRef; revision: string }
  | { status: 'pending' | 'unknown'; reconciliation: ProcessSourceRef; code: string }
  | { status: 'refused'; code: string }
export type ProcessFileFacts = { file: ProcessSourceRef; digest: string; bytes: number; mediaType: string }
export type ProcessStagedGrant = { transfer: ProcessSourceRef; grant: { url: string; method: 'PUT'; headers: Readonly<Record<string,string>>; expiresAt: string; bytes: number; digest: string } }
export type ProcessDeliveryGrant = { file: ProcessSourceRef; url: string; expiresAt: string; bytes: number; mediaType: string }
export interface ProcessStorageFacet<E> {
  beginProcessUpload(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { target: ProcessSourceRef; name: string; bytes: number; digest: string; mediaType: string }): Promise<ProcessBindingReceipt<ProcessStagedGrant>>
  claimProcessUpload(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { transfer: ProcessSourceRef }): Promise<ProcessBindingReceipt<ProcessFileFacts>>
  deliverProcessFile(c: ProcessBindingCall<E>, i: { file: ProcessFileFacts; eligibility: ProcessSourceRef }): Promise<ProcessQualification<ProcessDeliveryGrant>>
  disposeProcessFile(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { file: ProcessSourceRef; instruction: ProcessSourceRef }): Promise<ProcessBindingReceipt<{ file: ProcessSourceRef; state: 'restricted'|'completed'|'held'|'pending'|'unknown' }>>
  reconcileProcessTransfer(c: ProcessBindingCall<E>, i: { source: ProcessSourceRef; commandId: string }): Promise<ProcessBindingReceipt<ProcessFileFacts | ProcessStagedGrant | { file: ProcessSourceRef; state: 'restricted'|'completed'|'held'|'pending'|'unknown' }>>
}
```

Use the registered Storage consumer process, exact independently verified source/target scope, data region, allowance and source authority; map signUpload, claim, signDownload, remove and operationStatus. Selected Process mode requires signed staging and private protected signed delivery. Mediated-only/unsupported scope is not eligible; no arbitrary URLs, public URL, direct bucket, tokens in outputs/logs beyond authorised short-lived grant. Claim only exact staged size/media/digest and immutable reference after verified byte placement, as quarantined/unpublished evidence; no delivery until current Content Security eligibility and Process disclosure/audit authority. Preserve native transfer and original command identity on uncertainty. Disposal uses exact instruction, holds, reservations and copy status; completed only with actual qualified removal, pending/unknown/held remain so. Group/personal source retains its actual owner; verify explicit storage association and provider scope without broadening delivery.
