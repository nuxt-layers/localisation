# Localisation public contract

**Summary:** Localisation produces, checks, reviews and reuses translations of content that another artefact owns and authorises. Human translation works with no machine engine. The source owner alone adopts and publishes a translation. This document is the only integration handover: consumers, implementers and test substitutes need nothing else.

| Item | State |
|---|---|
| Contract | **Target contract**, contract version 1 (`1.0.0-target`) |
| Implementation | None |
| Release | None |
| Verification | None; no test or acceptance result is implied |

"Must", "refuses" and "guarantees" state requirements on a conforming implementation. "Refused" means nothing was committed or disclosed. A statement that applies only in a selected mode says so. A ready translation, a review, an export or an owner receipt never establishes publication, permission, legal sufficiency or semantic accuracy beyond what it states.

| Item | Value |
|---|---|
| Package | `@nuxt-layers/localisation` |
| Capability | Localisation, platform classification, contract version 1 |
| Implementation | Framework-independent TypeScript service, optional HTTP handler, optional Nuxt presentation |
| Error source, event prefix, setting and message namespace | `localisation` |
| HTTP base path | `/api/localisation/v1` |
| Persistence | PostgreSQL schema `localisation`, private to Localisation |

Localisation owns translation jobs, attempts, candidates, assignments, translation risk evaluation, validation findings, review dispositions, feedback, translation terminology, translation memory, handoff records, usage measurements and its outbox.

Localisation does not own original content, the published language variant, user preferences, identity, membership, roles, general approval procedures, moderation, legal determinations, financial meaning or provider credentials. It never writes another artefact's store. It is not needed to render interface messages, switch language, format dates or numbers, or route by locale.

## Install

```json
{ "dependencies": { "@nuxt-layers/localisation": "github:nuxt-layers/localisation#master" } }
```

Node.js 26 or later, ECMAScript modules with TypeScript declarations. No install scripts. PostgreSQL 18 through a `pg`-compatible pool.

### Entry points

| Import path | Runtime | Offers |
|---|---|---|
| `@nuxt-layers/localisation` | Server | `createLocalisation` and the adapters |
| `@nuxt-layers/localisation/contracts` | Any | Types, JSON Schemas (Draft 2020-12, closed objects), `LOCALISATION_PERMISSIONS`, `LOCALISATION_EVENTS`, `LOCALISATION_LIMITS`, `snapshotDigest`, `candidateDigest` |
| `@nuxt-layers/localisation/client` | Any | `createLocalisationClient` |
| `@nuxt-layers/localisation/http` | Server | `createLocalisationHttpHandler` |
| `@nuxt-layers/localisation/migrate` | Server | `migrateLocalisation` |
| `@nuxt-layers/localisation/errors` | Any | `localisationErrorCatalogue` |
| `@nuxt-layers/localisation/settings` | Any | `localisationSettingDeclarations` |
| `@nuxt-layers/localisation/testing` | Test only | `createLocalisationSubstitute` |
| `@nuxt-layers/localisation/nuxt` | Nuxt | Optional presentation layer |
| `@nuxt-layers/localisation/tailwind.css` | Nuxt | Tailwind source registration |
| `@nuxt-layers/localisation/i18n/en-GB.json` | Any | Message catalogue; native help ships in the package `help/` directory |
| `@nuxt-layers/localisation/capability` | Any | `capability.json` |

Nothing else is public. Only the `nuxt` and `tailwind.css` entries depend on Nuxt, Vue, `@nuxt-layers/ui` and `@nuxt-layers/theme-manager`; all four are optional peers.

### Composition

One operation composes the service. The host's complete Localisation wiring must not exceed 50 lines.

```ts
import { createLocalisation, localisationSettingsFromConfiguration } from '@nuxt-layers/localisation'
import { createLocalisationHttpHandler } from '@nuxt-layers/localisation/http'
import { migrateLocalisation } from '@nuxt-layers/localisation/migrate'

await migrateLocalisation({ pool: migrationPool, runtimeRole: 'localisation_runtime' })

const localisation = await createLocalisation({
  installationId, pool,
  resolveCaller, decide,
  settings: localisationSettingsFromConfiguration({ getConfiguration, getConfigurationChanges }),
  sources: { articles: articleSource },   // one SourceOwnerPort per owner namespace
  protect,                                // encryption of protected text
})
export const localisationHttp = createLocalisationHttpHandler({ localisation, baseUrl })
export const tasks = localisation.tasks   // run by the host's scheduler
export const relay = localisation.relay   // drains the outbox to your publisher
```

`createLocalisation` rejects with `LocalisationCompositionError` (`{ code: 'localisation.composition', field }`) when a required input is missing or malformed, a namespace is invalid, the database role or schema is unsafe or incompatible, or the migrations applied are not the ones expected. It composes nothing on failure and never substitutes a provider, a default policy or an in-memory store.

```ts
function migrateLocalisation(input: { pool: Pool; runtimeRole: string }): Promise<{ applied: string[]; version: number }>
```

The operator creates the `localisation` schema, owned by the migration role. Migration is transactional, records a digest of each migration and refuses a changed or unrecorded one. The runtime role must not own the schema or its tables, or hold superuser, `CREATEROLE`, `CREATEDB`, `REPLICATION` or `BYPASSRLS`.

### Signatures

```ts
type Diagnostic = { code: `localisation.${string}`; severity: 'info' | 'warning' | 'error' | 'critical'; component: string
  correlationId?: string; resource?: string; count?: number; durationMs?: number; outcome?: string }

type LocalisationOptions = {                    // types are under Host passes
  installationId: Id; pool: Pool; resolveCaller: ResolveCaller; decide: Decide
  settings: Settings; sources: Record<string, SourceOwnerPort>; protect: Protector
  clock?: { now(): string }; engines?: Engine[]; reviewers?: Reviewers; constraints?: Constraints
  safety?: Safety; referrals?: Referrals; procedures?: Procedures; evidence?: Evidence; cache?: Cache
  diagnostics?: (entry: Diagnostic) => void; publish?: (event: LocalisationEvent) => Promise<void>
}
function createLocalisation(options: LocalisationOptions): Promise<LocalisationService>
// LocalisationService: every operation, every service-only operation, tasks, relay, health, close

function localisationSettingsFromConfiguration(provider: { getConfiguration: Function; getConfigurationChanges: Function }): Settings
// pass Configuration's published server functions of those names

function createLocalisationHttpHandler(i: { localisation: LocalisationService; baseUrl: string }): (request: Request) => Promise<Response>
// resolveCaller receives this Request as its event

function createLocalisationClient(i: { baseUrl: string; fetch?: typeof fetch }): LocalisationClient

const localisationErrorCatalogue: Catalogue    // Error Normalisation catalogue, schema 1
const localisationSettingDeclarations: readonly ConfigurationSettingDeclaration[]   // Configuration's type
```

## Settings

There are no environment variables. Behaviour is set by effective settings read through the `settings` port, scoped by the platform, tenant and group. A host registers `localisationSettingDeclarations` in Configuration's catalogue. A narrower scope may only restrict a wider one. A personal language preference never changes processing policy.

| Key (`localisation.` +) | Default | Accepts and does |
|---|---|---|
| `supported-locales` | `['en-GB']` | 1 to 64 canonical BCP 47 tags |
| `default-locale` | `en-GB` | A supported tag |
| `fallback-locales` | `[]` | Ordered distinct supported tags; never crosses script for high-risk content |
| `enabled-modes` | `['human']` | Non-empty set of `human`, `local`, `remote`; a machine mode also needs an engine port |
| `provider-allowlist` | `[]` | `{ provider, model, version?, locations, purposes, classifications }` entries |
| `risk-rules` | `[]` | `RiskRule` entries; may raise a tier or add safeguards, never weaken the high tier |
| `allow-anonymous-reading` | `false` | Also needs the source owner's permission |
| `allow-high-risk-reading-aid` | `false` | Also needs the source owner's permission |
| `memory-reuse` | `source-only` | `source-only`, `disabled`; wider scopes need individually granted rights |
| `cache-enabled` | `false` | Allows the on-demand cache |
| `cache-ttl-seconds` | `86400` | 0 to 86400 |
| `reading-retention-days` | `7` | 0 to 7 |
| `closed-retention-days` | `90` | 0 to 3650 |
| `evidence-retention-days` | `365` | 0 to 3650 |
| `max-segments`, `max-scalars`, `max-batch`, `max-queued`, `max-concurrent`, `max-requests` | The ceilings under [Limits](#limits) | Positive integers; only reductions |
| `provider-timeout-seconds` | `30` | 1 to 30 |
| `on-demand-wait-millis` | `2000` | 0 to 2000 |
| `budget` | `{ amount: '0', unit: 'none', period: 'month' }` | Non-negative exact amount in a currency or provider unit per `day`, `week` or `month`; zero forbids paid remote work |
| `evidence-policy` | `{ independentAcknowledgement: [] }` | Actions that must not complete without independent evidence |
| `reviewer-requirements` | `{ high: { independent: true, qualification: true } }` | Qualification, assurance and independence by tier |

```ts
type RiskRule = { ruleId: string; match: { owner?: string; classification?: string; purpose?: Purpose; jurisdiction?: string }
  tier: 'low' | 'moderate' | 'high'; reviewRequired?: boolean; protectedPatterns?: string[]
  procedure?: string; independentEvidence?: boolean }
```

Settings are validated together and carry a revision. When they cannot be read, work that needs them is refused with `localisation.dependency-unavailable`; a stale value is never used for dispatch or protected disclosure. A tighter setting applies at once: affected pending and cached results are re-evaluated. A looser setting never approves an earlier candidate. Secrets and provider connections are never settings.

## Host passes

| Option | Required | Purpose | When absent or failing |
|---|---|---|---|
| `installationId` | Yes | Binds every record to one installation | Composition rejects |
| `pool` | Yes | Scoped runtime database | Composition rejects; operations `dependency-unavailable` |
| `resolveCaller` | Yes | Verified human, anonymous or service caller | `unauthenticated` |
| `decide` | Yes | Current access decision | Refused; never permission |
| `settings` | Yes | Effective settings and governed change | Affected work refused |
| `sources` | Yes (may be `{}`) | Source-owner authority by namespace | Source operations for an unregistered or failing owner are refused |
| `protect` | Yes | Encrypts and decrypts protected text | Affected work `dependency-unavailable` |
| `clock` | No (system clock) | `{ now(): string }`, ISO 8601 UTC, from a source the host's UTC assurance covers | A supplied port that fails: `time-unavailable`, with no fallback |
| `engines` | For `local` or `remote` mode | Machine translation | The mode is `unsupported-mode`; manual work continues |
| `reviewers` | For qualified review | Qualified findings and their status (Verification or the source authority) | `qualification-required`; the review stays held |
| `constraints` | Where policy, rights, holds or transfer facts apply | Privacy and Legal Compliance | Affected action refused; disposal held |
| `safety` | Where source or policy requires it | Current Content Security eligibility of the exact material | Affected work held |
| `referrals` | Where harmful content must be referred | Refers it to Moderation | The referral stays pending and is retried; a required hold stays |
| `procedures` | Where a procedure is mandatory | Opens and qualifies an approval case (Workflow) | `procedure-required`; the action stays pending |
| `evidence` | Where `evidence-policy` names an action | Independent evidence acknowledgement (Audit) | `evidence-unavailable`; the action does not complete |
| `diagnostics` | No | Receives diagnostic signals | Nothing else changes |
| `cache` | No | Derived on-demand cache | Cache bypassed; authority and storage unaffected |
| `publish` | No | Delivers outbox events (for example to Message Queue) | Events stay pending; queries and workers continue |

```ts
type Instant = string   // ISO 8601 UTC ending in Z
type Id = string        // canonical UUIDv7 for records Localisation creates
type Locale = string    // canonical BCP 47 tag

interface Pool { query(text: string, values?: readonly unknown[]): Promise<{ rows: Record<string, unknown>[] }>
  connect(): Promise<{ query: Pool['query']; release(): void }> }

type Assurance = { level: string; phishingResistant: boolean; authenticatedAt?: Instant; phishingResistantAt?: Instant; expiresAt?: Instant }
type Caller = {
  installationId: Id; tenantId: Id | null; subjectId: Id | null
  kind: 'anonymous' | 'person' | 'service'
  actingGroupId?: Id; purpose?: string; assurance: Assurance
  abuseScope?: string       // opaque rate-limit handle; required for anonymous callers
  correlationId?: string
}
type ResolveCaller = (event: unknown) => Promise<Caller | null>

type Resource = { tenantId: Id | null; ownerGroupId: Id | null; type: ResourceType; id: string; purpose: string; owner?: string }
type ResourceType = 'installation' | 'tenant' | 'job' | 'candidate' | 'attempt' | 'handoff' | 'glossary' | 'memory' | 'feedback' | 'source' | 'operation'
type Decide = (caller: Caller, action: Permission, resource: Resource) => Promise<{ allowed: boolean; reason?: string }>
```

`subjectId` comes only from server-side identity resolution, never from a request. A service caller has no human assurance, and none is invented. A missing, rejected, timed-out or malformed decision refuses.

### Source owner port

The owning artefact implements this port. The host binds one per registered namespace (`/^[a-z][a-z0-9-]{0,62}$/`).

```ts
type Purpose = 'reading-aid' | 'owner-candidate' | 'interface-resource' | 'terminology'
type Classification = 'public' | 'internal' | 'confidential' | 'restricted'

type SourceRef = {
  owner: string; resourceId: string; fieldId?: string
  sourceRevision: string            // immutable
  sourceDigest: string              // snapshotDigest of the segments at that revision
  sourceLocale: Locale | 'und'
}

type SourceAuthority = {
  outcome: 'allowed' | 'denied' | 'unknown'
  currentRevision: string; currentDigest: string
  classification: Classification; audienceRef: string
  scope: Scope; permittedSegmentIds: string[] | 'all'
  policyRevision: string; jurisdiction?: string
  allowAnonymousReading: boolean; allowHighRiskReadingAid: boolean; allowRemoteProcessing: boolean
  authorityRef: string; observedAt: Instant; validUntil: Instant
}

type Scope = { level: 'public-source' | 'personal' | 'group' | 'organisation' | 'tenant' | 'installation'
  tenantId?: Id; organisationId?: Id; groupId?: Id; principalId?: Id }

interface SourceOwnerPort {
  authoriseSource(i: { caller: Caller; source: SourceRef; purpose: Purpose
    action: 'read' | 'translate' | 'disclose' | 'send-to-provider' | 'reuse' | 'export' | 'handoff' }): Promise<SourceAuthority>
  readSource(i: { caller: Caller; source: SourceRef; purpose: Purpose }): Promise<{ source: SourceRef; segments: Segment[] }>
  queryVariant?(i: { caller: Caller; source: SourceRef; targetLocale: Locale }): Promise<OwnerVariant>
  acceptCandidate?(i: HandoffPayload, operationKey: string): Promise<OwnerReceipt>   // push mode
  queryHandoff?(operationKey: string): Promise<OwnerReceipt>
}
type OwnerVariant = { status: 'published' | 'unpublished' | 'withdrawn' | 'unknown'; ownerRevision?: string; observedAt: Instant }
type OwnerReceipt = { status: 'accepted' | 'rejected' | 'pending' | 'unknown'; receiptRef?: string; ownerRevision?: string
  publicationStatus?: OwnerVariant['status']; reason?: string; observedAt: Instant }
type HandoffPayload = { handoffId: Id; candidate: CandidateView; source: SourceRef; targetLocale: Locale; purpose: Purpose }
```

Localisation asks for fresh authority before every disclosure and commitment; an expired `validUntil`, another revision or digest, `denied`, `unknown` or a rejection refuses. An owner without `acceptCandidate` collects the candidate by export and reports its receipt with `observeOwnerReceipt`. No owner call may wait on a translation.

### Other ports

```ts
interface Settings {
  read(i: { tenantId: Id | null; groupId?: Id }): Promise<{ revision: string; values: Record<string, unknown> } | 'unavailable'>
  requestChange(i: { caller: Caller; scope: Scope; expectedRevision: string; patch: Record<string, unknown>; reason: string; requestId: string }):
    Promise<{ changeId: string; status: 'applied' | 'pending' | 'rejected' }>
}
interface Protector {   // host key custody, for example over @nuxt-layers/cryptographic
  protect(i: { bytes: Uint8Array; context: ProtectionContext }): Promise<Uint8Array>
  unprotect(i: { bytes: Uint8Array; context: ProtectionContext }): Promise<Uint8Array>
}
type ProtectionContext = { installationId: Id; tenantId: Id | null; recordType: string; recordId: Id }

interface Engine {      // remote engines are bound through Integrations
  provider: string; mode: 'local' | 'remote'
  submit(i: { attemptId: Id; segments: Segment[]; sourceLocale: Locale; targetLocale: Locale; terms: Term[]; deadline: Instant }): Promise<EngineResult>
  reconcile?(i: { attemptId: Id; providerReference?: string }): Promise<EngineResult>
  cancel?(i: { attemptId: Id; providerReference?: string }): Promise<void>
}
type EngineResult =
  | { status: 'succeeded'; segments: TargetSegment[]; model: string; version?: string; units?: Measured[]; providerReference?: string }
  | { status: 'failed'; reason: string; units?: Measured[]; providerReference?: string }
  | { status: 'pending' | 'unknown'; providerReference?: string }
type Measured = { unit: string; quantity: string }

type EvidenceRef = { reference: string; revision?: string; validUntil: Instant }

// Verification, or the source authority
type Reviewers = (i: { caller: Caller; reviewerId: Id; purpose: Purpose
  claim: { sourceLocale: Locale; targetLocale: Locale; domain: string }
  attestationRefs: string[]; finding?: EvidenceRef }) =>
  Promise<{ outcome: 'qualified' | 'not-qualified' | 'indeterminate' | 'pending' | 'unavailable'
    finding?: EvidenceRef; assurance?: string; caveats?: string[] }>

type Constraints = (i: { caller: Caller; source?: SourceRef; action: string; purpose: Purpose; destination?: string; at: Instant }) =>
  Promise<{ outcome: 'permitted' | 'restricted' | 'unknown'; holds?: string[]; maximumRetentionDays?: number; reason?: string }>

// Content Security
type Material = { owner: string; resourceId: string; revision: string; digest: string }
type Safety = (i: { caller: Caller; material: Material; segments: Segment[] | TargetSegment[]; locale: Locale | 'und'
  stage: 'admission' | 'exposure'; audienceRef: string; purpose: Purpose }) =>
  Promise<{ decision: 'satisfied' | 'not-required' | 'indicator' | 'incomplete' | 'unavailable'; evidence?: EvidenceRef }>

// Moderation
type Referrals = (i: { referralId: Id; material: Material; scope: Scope; locale: Locale
  category: 'harmful'; reason: string; detection?: EvidenceRef }) =>
  Promise<{ status: 'accepted' | 'pending' | 'refused' | 'unavailable'; receiptRef?: string }>

// Workflow
type ProcedureSubject = { candidateId: Id; revision: number; digest: string; profile: 'sha256-v1'; operation: 'approve' | 'handoff' }
interface Procedures {
  open(i: { requestId: Id; procedure: string; subject: ProcedureSubject; scope: Scope
    requesterId: Id; participantIds: Id[]; validUntil?: Instant; correlationId?: string }):
    Promise<{ status: 'pending' | 'refused' | 'unavailable'; procedureRef?: string }>
  outcome(i: { procedureRef: string; subject: ProcedureSubject }):
    Promise<{ qualification: 'valid' | 'invalid' | 'pending' | 'unavailable'
      disposition?: 'approved' | 'rejected' | 'expired' | 'withdrawn' | 'cancelled' | 'contested'; evidence?: EvidenceRef }>
  observe(i: { procedureRef: string; observation: 'executed' | 'abandoned' | 'changed'; subject: ProcedureSubject }): Promise<void>
}
type Evidence = (record: EvidenceRecord) => Promise<{ status: 'accepted'; evidenceId: string } | { status: 'pending' | 'rejected' | 'unavailable' }>
type Cache = { get(key: string): Promise<Uint8Array | null>; set(key: string, value: Uint8Array, ttlSeconds: number): Promise<void>; delete(keys: string[]): Promise<void> }
```

### Qualification, safety, moderation and procedures

- **Qualification.** A high-tier approval needs a `qualified` finding for the reviewer, language pair and domain. The finding is checked again before the candidate is disclosed or handed off; one that is expired, revoked or no longer `qualified` makes the candidate `stale`.
- **Safety.** A translation is new material and needs its own assessment: the source's result never covers it. Source material has `owner` and `resourceId` from its `SourceRef`; a candidate has `owner: 'localisation'`, its `candidateId` and `candidateDigest`. `satisfied` and `not-required` proceed; `indicator` refuses (`policy-prohibited`); `incomplete` and `unavailable` hold the work (`dependency-unavailable`). Eligibility is asked again at each disclosure and handoff, and before text goes to an engine where policy requires it.
- **Moderation.** `harmful` feedback, and a safety indicator where policy requires it, are referred once per candidate. Where policy requires a hold, the candidate is `restricted` until an action arrives. Moderation never calls Localisation: the host's adapter collects its action intents, applies each with `applySourceAction` and returns the receipt. Moderation of the original content reaches Localisation through the source owner's authority.
- **Procedures.** Localisation vouches for the candidate it submits and names the translator and reviewer as participants. The action proceeds only when `qualification` is `valid` and `disposition` is `approved` for the exact subject, checked at the time of commitment and used once. A procedure never replaces qualified review, and risk alone never requires one.

### Events and scheduled work

`localisation.relay({ publish?, limit? })` delivers committed events at least once, in order for each entity, and returns `{ delivered, pending }`. A rejected `publish` leaves the event pending. Deduplicate by `eventId`. Delivery is not consumer action.

```ts
type LocalisationEvent = { eventId: Id; source: 'localisation'; type: `localisation.${EventName}`; version: 1
  scope: Scope; entity: { type: ResourceType; id: Id; revision: number }; actorId: Id | null
  effectiveAt: Instant; recordedAt: Instant; correlationId?: string; causeId?: Id
  data: { state?: string; reason?: string; locale?: Locale; measurementId?: Id; quantity?: string; unit?: string } }
type EventName = 'job-accepted' | 'job-state-changed' | 'candidate-created' | 'validation-completed' | 'review-decided'
  | 'candidate-restricted' | 'handoff-state-changed' | 'glossary-activated' | 'glossary-retired' | 'memory-changed'
  | 'feedback-triaged' | 'restriction-applied' | 'disposal-completed' | 'usage-measured' | 'usage-corrected'
```

Events never carry text, credentials or a reviewer's private details.

`localisation.tasks` is `readonly { name: string; every: string; run(): Promise<void> }[]` (`every` as an ISO 8601 duration). The host runs them on its scheduler; Localisation owns their checkpoints. Runs are idempotent, never overlap a claim, and resume missed work.

| Task | Every | Does |
|---|---|---|
| `localisation.work` | `PT5S` | Validation, engine execution, handoff |
| `localisation.reconcile` | `PT1M` | Uncertain attempts and receipts; backs off to 15 minutes, escalates after 24 hours |
| `localisation.expire` | `PT1H` | Cache and retention sweeps |
| `localisation.revalidate` | `P1D` | Memory rights; active entries are revalidated at least every 90 days |

`localisation.health(call)` reports readiness, missing features, backlog, oldest outbox age and uncertain counts. `localisation.close()` stops new claims, finishes bounded transactions and releases leases; it never asserts that remote work was cancelled.

## Client and server functions

### Calling

Server code calls the service; browsers call the client, which mirrors it over HTTP. Both take the same inputs, enforce the same rules and return the same values.

```ts
type Permission = `localisation.${string}`     // the suffixes under Permissions
// ErrorCode is a suffix under Errors. Operation, Inputs and Outputs are the names, inputs and outputs under Operations.
type Call = { caller: Caller; correlationId?: string; signal?: AbortSignal }
type Result<T> = { ok: true; value: T } | { ok: false; error: LocalisationError }
type LocalisationError = { schemaVersion: 1; code: `localisation.${ErrorCode}`; category: string
  messageKey: `localisation.error.${ErrorCode}`; retry: 'yes' | 'no' | 'conditional' | 'unknown'
  outcome: 'rejected' | 'not_committed' | 'uncertain' | 'unknown'
  field?: string; limit?: number; retryAfterSeconds?: number; correlation?: string }

type Command = { operationKey: string }             // 1 to 128 characters, unique per intent
type Update = Command & { expectedRevision: number }
type Receipt = { operationId: Id; status: 'accepted' | 'rejected' | 'pending'
  commitment: 'committed' | 'not-committed' | 'unknown'
  resultId?: Id; revision?: number; reason?: string
  nextAction?: 'none' | 'poll' | 'reconcile' | 'review' | 'rework' | 'hand-off' | 'retry-later'
  handle?: string }                                 // anonymous requests only; secret, stored as a digest

type Query = { scope?: Scope; cursor?: string; limit?: number }   // limit 1 to 100, default 25
type Page<T> = { items: T[]; cursor?: string; scope: Scope; revision: string; observedAt: Instant
  completeness: 'complete' | 'partial' | 'unknown' }

type LocalisationOperations = { [name in Operation]: (call: Call, input: Inputs[name]) => Promise<Result<Outputs[name]>> }
type LocalisationClient = { [name in Operation]: (input: Inputs[name]) => Promise<Result<Outputs[name]>> }
```

With only `translate`, `listJobs` returns the jobs assigned to the caller; with only `review`, the jobs awaiting a review the caller may decide. Pages sort by `updatedAt` descending then `id`; glossary and memory lists may sort by term. Access scope bounds a search before matching and counting, so totals never reveal hidden records.

### Models

```ts
type Format = 'plain' | 'structured' | 'interface-message'
type Part = { type: 'text'; value: string } | { type: 'code'; id: string; kind: 'open' | 'close' | 'standalone'; data?: string }
type Parameter = { name: string; type: 'string' | 'number' | 'date' | 'time' | 'plural' | 'select' }
type Segment = { segmentId: string; format: Format
  content: string | Part[]              // Part[] exactly when format is structured
  sourceLocale?: Locale; translatable: boolean
  protectedSpans?: { start: number; end: number }[]   // Unicode scalar offsets in text
  parameters?: Parameter[] }            // interface-message: ICU MessageFormat arguments
type TargetSegment = { segmentId: string; content: string | Part[] }

type JobState = 'queued' | 'translating' | 'checking' | 'rework' | 'reviewing' | 'ready' | 'blocked' | 'failed'
  | 'reconciling' | 'cancelled' | 'refused' | 'stale' | 'restricted'
type Tier = 'low' | 'moderate' | 'high'
type Priority = 'normal' | 'urgent'
type Method = 'human' | 'machine' | 'post-edited'
type Versioned = { id: Id; scope: Scope; revision: number; createdAt: Instant; updatedAt: Instant }

type JobView = Versioned & { source: SourceRef; targetLocale: Locale; purpose: Purpose; tier: Tier; tierReasons: string[]
  state: JobState; stateReason?: string; priority: Priority; assigneeId?: Id; candidateId?: Id
  progress: { completed: number; total: number }; deadline?: Instant; retentionUntil?: Instant; operationId: Id
  nextReconcileAt?: Instant; handoffId?: Id }
type Finding = { findingId: Id; code: FindingCode; severity: 'blocking' | 'advisory'; segmentId?: string; resolved?: boolean }
type FindingCode = 'missing-segment' | 'invalid-locale' | 'structure-mismatch' | 'placeholder-mismatch' | 'protected-span-changed'
  | 'markup-not-permitted' | 'forbidden-term' | 'glossary-inconsistent' | 'number-changed' | 'possible-omission'
  | 'ambiguous-term' | 'uncertain-source-language' | 'expansion-exceeded'
type CandidateView = Versioned & { jobId: Id; predecessorId?: Id; sourceDigest: string; candidateDigest: string
  targetLocale: Locale; segments: TargetSegment[]; method: Method
  provider?: { name: string; model: string; version?: string }
  glossaryVersions: string[]; findings: Finding[]; policyRevision: string
  state: 'checking' | 'rework' | 'awaiting-review' | 'eligible' | 'refused' | 'superseded' | 'stale' | 'restricted'
  authorId: Id | null }
type ReviewView = { id: Id; candidateId: Id; candidateDigest: string; decision: 'approve' | 'rework' | 'refuse'
  reason: string; reviewerId: Id; qualification?: EvidenceRef; decidedAt: Instant; supersedes?: Id }
type HandoffState = 'not-requested' | 'pending' | 'accepted' | 'rejected' | 'unknown' | 'withdrawn'
type HandoffView = Versioned & { candidateId: Id; owner: string; state: HandoffState; receipt?: OwnerReceipt; reason?: string }
type Term = { termId: string; sourceTerm: string; sense?: string; context?: string; preferred: string
  allowed?: string[]; forbidden?: string[] }
type GlossaryView = Versioned & { name: string; sourceLocale: Locale; targetLocale: Locale; domain: string; version: number
  state: 'draft' | 'active' | 'retired'; rights: string; effectiveAt?: Instant; expiresAt?: Instant; terms: Term[] }
type MemoryView = Versioned & { sourceSegment: Segment; targetSegment: TargetSegment; sourceLocale: Locale; targetLocale: Locale
  candidateId: Id; reviewId: Id; rights: string; domain?: string; expiresAt?: Instant; state: 'eligible' | 'restricted' | 'retired' }
type FeedbackView = Versioned & { candidateId: Id; candidateDigest: string; rating?: 'useful' | 'not-useful'
  category?: 'accuracy' | 'terminology' | 'fluency' | 'formatting' | 'harmful' | 'other'; proposal?: TargetSegment[]
  state: 'open' | 'triaged' | 'accepted-for-rework' | 'dismissed' | 'withdrawn'; disposition?: string }
type Measurement = { measurementId: Id; version: number; jobId: Id; attemptId?: Id; scope: Scope
  unit: 'unicode-scalars' | 'milliseconds' | string; quantity: string; periodStart: Instant; periodEnd: Instant
  observedAt: Instant; recordedAt: Instant; status: 'provisional' | 'confirmed' | 'unknown'; correctionOf?: Id }
```

### Operations

`Permission` shows the suffix after `localisation.`. `public` means a source-authorised public read, never anonymous administration. Paths follow `/api/localisation/v1`.

| Operation | HTTP | Permission | Input | Output |
|---|---|---|---|---|
| `resolveLocale` | `POST /locales/resolve` | `public` | `{ requested?, preferred?, sourceLocale? }` | `{ outcome: 'resolved' \| 'unsupported', locale?, fallbacks, direction, script? }` |
| `resolveTranslation` | `POST /resolve` | `read` or `public` | `{ source, targetLocale, purpose }` | `Resolution` |
| `requestTranslation` | `POST /jobs` | `request` or `public` reading aid | `Command & TranslationRequest` | `Receipt` |
| `requestBatch` | `POST /jobs/batch` | `request` | `{ items: (Command & TranslationRequest)[] }` (1 to 20) | `{ receipts: Result<Receipt>[] }`, not atomic |
| `listJobs` | `GET /jobs` | `manage`; `translate` or `review` for one's own work | `Query & { state?, locale?, assigneeId?, purpose?, from?, to? }` | `Page<JobView>` |
| `getJob` | `GET /jobs/{id}` | `read` | `{ jobId, handle? }` | `JobView` |
| `assignJob` | `POST /jobs/{id}/assign` | `manage` | `Update & { jobId, assigneeId }` | `Receipt` |
| `submitCandidate` | `POST /jobs/{id}/candidates` | `translate` | `Update & { jobId, segments, method: 'human' \| 'post-edited', predecessorId? }` | `Receipt` |
| `getCandidate` | `GET /candidates/{id}` | `read` | `{ candidateId, handle? }` | `CandidateView` |
| `listCandidates` | `GET /jobs/{id}/candidates` | `review` | `Query & { jobId, state? }` | `Page<CandidateView>` |
| `decideReview` | `POST /candidates/{id}/review` | `review` | `Update & { candidateId, candidateDigest, decision, reason, resolutions?: { findingId, reason }[], qualificationRefs?, procedureRef? }` | `Receipt` |
| `cancelJob` | `POST /jobs/{id}/cancel` | `cancel` | `Update & { jobId, reason, handle? }` | `Receipt`; `pending` while reconciling |
| `retryJob` | `POST /jobs/{id}/retry` | `manage` | `Update & { jobId, reason, provider?, acceptDuplicateCost? }` | `Receipt` |
| `reconcileAttempt` | `POST /attempts/{id}/reconcile` | `operate` | `Update & { attemptId, evidenceRef?, closeAsUnknown? }` | `Receipt` |
| `requestHandoff` | `POST /candidates/{id}/handoff` | `handoff` | `Command & { candidateId, purpose }` | `Receipt` |
| `getHandoff` | `GET /handoffs/{id}` | `read` | `{ handoffId }` | `HandoffView` |
| `reconcileHandoff` | `POST /handoffs/{id}/reconcile` | `handoff` | `Update & { handoffId, evidenceRef? }` | `Receipt` |
| `listGlossaries` | `GET /glossaries` | `terminology.read` | `Query & { sourceLocale?, targetLocale?, domain?, state? }` | `Page<GlossaryView>` (without terms) |
| `getGlossary` | `GET /glossaries/{id}` | `terminology.read` | `{ glossaryId, version? }` | `GlossaryView` |
| `saveGlossary` | `POST /glossaries`, `PUT /glossaries/{id}` | `terminology.manage` | `Command & { glossaryId?, expectedRevision?, scope, name, sourceLocale, targetLocale, domain, terms, expiresAt? }` | `Receipt` for a draft |
| `activateGlossary` | `POST /glossaries/{id}/activate` | `terminology.manage` | `Update & { glossaryId, version, rights, effectiveAt? }` | `Receipt` |
| `retireGlossary` | `POST /glossaries/{id}/retire` | `terminology.manage` | `Update & { glossaryId, reason }` | `Receipt` |
| `suggestMemory` | `POST /memory/suggest` | `memory.read` | `{ segment, sourceLocale, targetLocale, purpose, scope, source? }` | `{ suggestions: { entry: MemoryView, match: 'exact' \| 'fuzzy', similarity: number }[] }` (at most 20; similarity 0 to 1) |
| `listMemory` | `GET /memory` | `memory.read` | `Query & { locale?, domain?, state?, expiresBefore? }` | `Page<MemoryView>` |
| `promoteMemory` | `POST /memory` | `memory.manage` | `Command & { candidateId, segmentId, rights, scope, expiresAt? }` | `Receipt` |
| `restrictMemory` | `POST /memory/{id}/restrict` | `memory.manage` | `Update & { entryId, reason, expiresAt? }` | `Receipt` |
| `submitFeedback` | `POST /candidates/{id}/feedback` | `feedback` or `public` | `Command & { candidateId, candidateDigest, rating?, category?, proposal?, handle? }` (at least one of the three) | `Receipt` |
| `listFeedback` | `GET /feedback` | `feedback.manage` | `Query & { candidateId?, category?, state?, from?, to? }` | `Page<FeedbackView>` |
| `triageFeedback` | `POST /feedback/{id}/triage` | `feedback.manage` | `Update & { feedbackId, disposition: 'accepted-for-rework' \| 'dismissed' \| 'triaged', reason }` | `Receipt` |
| `withdrawFeedback` | `POST /feedback/{id}/withdraw` | `feedback` | `Update & { feedbackId, handle? }` | `Receipt` |
| `getCoverage` | `GET /coverage` | `coverage.read` | `Query & { owner, resourceId?, sourceRevision?, targetLocale? }` | `Page<{ source, targetLocale, candidate: 'missing' \| 'pending' \| 'ready' \| 'stale', publication: OwnerVariant }>` |
| `queryUsage` | `GET /usage` | `reporting.read` | `Query & { from, to, sourceLocale?, targetLocale?, method?, unit?, status? }` | `Page<Measurement>` |
| `querySummary` | `GET /summary` | `reporting.read` | `{ scope, from, to, groupBy: ('locale' \| 'tier' \| 'state' \| 'method')[] }` | `Summary` |
| `importResources` | `POST /imports` | `portability.manage` | `Command & { format: 'json' \| 'xliff-2.1', scope, source?, document }` | `{ items: { ref, status: 'accepted' \| 'rejected' \| 'unknown', reason? }[] }` |
| `exportResources` | `POST /exports` | `portability.manage` | `{ model: 'jobs' \| 'candidates' \| 'glossaries' \| 'memory' \| 'feedback' \| 'usage', format: 'json' \| 'csv' \| 'xliff-2.1', filters?, cursor? }` | `{ mediaType, document, manifest, cursor? }` |
| `getSettings` | `GET /settings` | `policy.manage` | `{ scope }` | `{ revision, values, sources }` |
| `requestSettingsChange` | `POST /settings/changes` | `policy.manage` | `Command & { scope, expectedRevision: string, patch, reason }` | `Receipt` (the change belongs to Configuration) |
| `restrictRecords` | `POST /restrictions` | `privacy.manage` | `Command & Restriction` | `Receipt` |
| `getOperation` | `GET /operations/{id}` | `read` | `{ operationId }` | `Receipt` |
| `getHealth` | `GET /health` | `operate` | `{ scope }` | `Health` |

```ts
type TranslationRequest = { source: SourceRef; segments?: Segment[]; targetLocale: Locale; purpose: Purpose
  priority?: Priority; mode?: 'human' | 'local' | 'remote'; provider?: string; deadline?: Instant }
type Resolution =
  | { outcome: 'available'; candidate: CandidateView }
  | { outcome: 'original'; reason: 'same-language' | 'not-translated' }
  | { outcome: 'pending'; jobId?: Id }
  | { outcome: 'unavailable'; reason: ErrorCode }
type Restriction = { record: { type: ResourceType; id: Id }; action: 'restrict' | 'lift' | 'erase' | 'hold' | 'release-hold'
  authorityRef: string; purpose: string; effectiveAt: Instant; expiresAt?: Instant; reason: string }
type Summary = { scope: Scope; from: Instant; to: Instant; observedThrough: Instant; completeness: 'complete' | 'partial' | 'unknown'
  groups: { key: Record<string, string>; jobs: number; candidates: number; feedback: number; reviewBacklog: number
    reviewLatencyMillis?: { p50: number; p95: number }; attempts: { succeeded: number; unknown: number; total: number }
    units: Measured[]; cacheHits: { numerator: number; denominator: number }; suppressed: boolean }[] }
type Health = { ready: boolean; features: { name: string; available: boolean; reason?: ErrorCode }[]
  pending: number; uncertain: number; oldestOutboxSeconds: number | null; oldestWorkSeconds: number | null }
```

An anonymous caller may call `getJob`, `getCandidate`, `cancelJob`, `submitFeedback` and `withdrawFeedback` only for its own request, by presenting its `handle`; `decide` receives these as `localisation.public`. Repeating a request with the same `operationKey` and `abuseScope` returns the same `handle`.

If `segments` are omitted from a request, Localisation reads them with `readSource`. Supplied segments must match `sourceDigest`; a client claim is never authority.

Over HTTP, path parameters fill the matching input field, `GET` inputs are query parameters and other inputs are a JSON body. Success is `200`, `201` for a created record and `202` for durably pending work. A failure is an RFC 9457 problem body carrying the permitted `LocalisationError` fields. State changes must come from the `Origin` given as `baseUrl`. Every response carries `Cache-Control: no-store`.

### Service-only operations

These have no public HTTP route. The caller is an authenticated service; each call is deduplicated, checked against the current version and scope, grants no new right, and returns a `Receipt`.

| Function | Input |
|---|---|
| `observeSourceChange` | `{ eventId, source: SourceRef, change: 'revised' \| 'withdrawn' \| 'restricted', effectiveAt }` |
| `observeProviderOutcome` | `{ eventId, attemptId, result: EngineResult }` |
| `observeOwnerReceipt` | `{ eventId, handoffId, candidateDigest, receipt: OwnerReceipt }` |
| `runDueWork` | `{ workerId, limit }` |
| `readOutbox`, `acknowledgeOutbox` | `{ cursor?, limit }`, `{ eventIds }` |
| `applyQualifiedRestriction` | `Restriction & { eventId, evidenceRef }` |
| `applySourceAction` | `{ eventId, actionId, candidateId, expectedRevision, effect: 'restrict' \| 'restore', decisionRef, expiresAt? }` |

`applySourceAction` acts only on Localisation's own candidates. `restore` lifts only that action's restriction, after revalidation; its expiry never releases another hold.

Remote providers report through Integrations' callback intake, never an unverified public callback. A source-change event speeds invalidation; it never replaces asking the owner.

### States

| State | Leaves for | When |
|---|---|---|
| `queued` | `translating`, `cancelled`, `stale`, `blocked` | A translator or engine takes it; cancel; source or policy no longer valid |
| `translating` | `checking`, `failed`, `reconciling`, `cancelled` | Candidate submitted; known failure; uncertain remote effect; cancel confirmed |
| `checking` | `rework`, `reviewing`, `ready` | Blocking finding; review mandatory; low-risk valid reading aid |
| `reviewing` | `ready`, `rework`, `refused`, `blocked` | Decision on the exact candidate; a procedure or evidence is pending |
| `rework` | `checking` | A new immutable candidate is submitted |
| `ready` | `stale`, `restricted` | Source, policy or qualification changes; withdrawal |
| `blocked`, `failed` | `queued`, `cancelled` | Authorised retry after correction |
| `reconciling` | `checking`, `failed`, `cancelled` | The original attempt's outcome is confirmed; otherwise it stays `unknown` |
| `cancelled`, `refused`, `stale`, `restricted` | None | A new revision or policy basis needs a new request. A competent authority may lift a restriction after revalidation; an obsolete approval is never restored |

`ready` means an eligible candidate, not publication. A handoff has its own state (`HandoffState`); `accepted` is the owner's receipt, not proof of publication, and no receipt is `unknown`.

Attempts are `reserved`, `sent`, `succeeded`, `failed`, `cancelled` or `unknown`, at most one active per job. Budget is reserved before dispatch. An `unknown` attempt keeps its reservation and is never silently sent again or to another provider. Without provider reconciliation an operator may close it as unknown; a later attempt needs `acceptDuplicateCost: true`.

### Risk and validation

| Tier | Rules |
|---|---|
| `low` (ordinary posts, notices, permitted dynamic labels) | Machine translation may be shown without prior review, labelled with method, source language and limitations, with the original offered. Interface resources still need owner acceptance |
| `moderate` (product, support, technical) | Required terminology, preservation checks and the owner's safeguards; a reading aid is visibly separate from authoritative instructions or terms; failed checks, ambiguity or consequential use escalate to review |
| `high` (legal, regulated, medical, safety-critical, consequential financial) | Qualified human review before any approved representation; no reading aid unless owner and legal policy permit it; no automatic approval or fallback; the translator never approves their own work |

The strongest applicable source, installation, tenant, privacy and legal restriction wins. An unknown mandatory fact blocks the action. Public visibility does not make content low risk, and permission to read is not permission to send it to a provider.

Every candidate is checked for complete segments, a valid locale, equivalent structure and codes, placeholder names, types, counts and plural or select branches, unchanged protected spans, permitted markup, forbidden terms and glossary consistency, with advisory warnings for changed numbers, omissions and ambiguity. A blocking finding stops approval, reuse and handoff; a correction is a new candidate that is checked again.

Locale negotiation uses canonical BCP 47 tags and RFC 4647 lookup against the supported set: an explicit supported request wins over the preference, then the default. An explicit unsupported target is refused, never replaced. A same-language request returns the original, not a translation. Translation never converts currencies, units or instants, and keeps names, identifiers, URLs, markup boundaries and placeholders unless an owner rule permits a change.

### Digests

`snapshotDigest(segments)` and `candidateDigest({ sourceDigest, targetLocale, segments })` return the lower-case hexadecimal SHA-256 (`sha256-v1`) of the UTF-8 bytes of the RFC 8785 canonical JSON of their argument. Segment order is significant; absent optional members are omitted. No Unicode normalisation is applied.

```ts
function snapshotDigest(segments: readonly Segment[]): Promise<string>
function candidateDigest(input: { sourceDigest: string; targetLocale: Locale; segments: readonly TargetSegment[] }): Promise<string>
```

### Terminology, memory and feedback

Active glossary versions are immutable. Source-specific requirements come before project, group, tenant and installation ones, where no stronger restriction applies. Conflicting mandatory terms at one precedence give `term-conflict`. A language pair is one direction only.

Memory holds only reviewed segments with rights. Exact and fuzzy matches are suggestions and are validated against the new source; high-risk reuse is always reviewed. Widening scope needs the source owner's rights and manager approval. There is no unrestricted cross-tenant memory, and nothing is kept to train a provider or model.

Feedback binds to one candidate digest and locale, with one active rating per reporter or anonymous handle. A proposed correction becomes a new candidate through normal checks; it never edits a source or enters memory by itself.

### Idempotency and concurrency

The same caller, scope, operation, `operationKey` and input returns the original outcome, after a fresh authority check. A changed input gives `idempotency-conflict`. A stale `expectedRevision` gives `revision-conflict`; concurrent claims, approvals, activations and cancellations never overwrite each other. State, decisions, reservations and events commit in one transaction. After an uncertain failure, read `getOperation` or repeat with the same key; never invent a new one.

Aborting `signal` before commit cancels the call. After commit it stops waiting only. A request never holds a connection open for an engine; on-demand resolution waits at most `on-demand-wait-millis`, then answers `pending`.

### Limits

`LOCALISATION_LIMITS` publishes these ceilings.

| Limit | Ceiling |
|---|---|
| Supported locales per scope | 64 |
| Segments and Unicode scalars per request | 100 and 50,000 |
| Items per batch | 20 |
| Decoded import or export page | 1 MiB |
| Page size (default) | 100 (25) |
| Active memory entries and glossary terms per tenant | 100,000 and 10,000 |
| Queued jobs per tenant | 1,000 |
| Active engine attempts per tenant and installation | 4 and 32 |
| Requests | 60 per hour per anonymous abuse scope; 120 per minute per signed-in principal |
| Candidate expansion | Four times the source, at most 200,000 scalars |
| Parser depth; memory suggestions | 32; 20 |

Exceeding a limit gives `rate-limit`, `capacity-limit` or `budget-limit`, with safe retry guidance. Tenant queues are isolated and scheduled fairly.

With healthy local PostgreSQL and IAM, 100 concurrent readers, 10 simultaneous human submissions and 10,000 jobs, the targets are p95 under 300 ms for single reads, 500 ms for paged reads and 1 s for command acceptance. No provider completion time is guaranteed.

### Errors

`code` is `localisation.<suffix>` and follows Error Normalisation schema 1. Operations return errors; they do not throw.

| Suffix | Status | Meaning and what to do |
|---|---|---|
| `invalid-input`, `invalid-locale`, `invalid-structure`, `invalid-format` | 400 | Correct the input |
| `unsupported-locale`, `unsupported-format`, `unsupported-mode` | 422 | Choose a supported option |
| `unauthenticated` | 401 | Sign in |
| `denied`, `policy-prohibited`, `transfer-prohibited`, `qualification-required`, `procedure-required` | 403 | Correct the authority or policy first |
| `not-found` | 404 | Absent, or hidden from you |
| `revision-conflict`, `idempotency-conflict`, `term-conflict`, `stale-source`, `stale-candidate`, `stale-policy`, `invalid-state`, `legal-hold` | 409 | Reload or reconcile; a hold needs lawful authority |
| `provider-failed`, `validation-failed`, `handoff-rejected` | 409 | A known failure; correct it, then retry |
| `rate-limit`, `capacity-limit`, `budget-limit` | 429 | Wait, reduce load or change the allowance |
| `provider-unavailable`, `dependency-unavailable`, `evidence-unavailable`, `time-unavailable` | 503 | Restore the prerequisite; do not retry blindly |
| `outcome-unknown`, `handoff-unknown` | 503 | The original effect is uncertain; reconcile only |
| `internal`, `unclassified` | 500 | Outcome unknown unless the operation says otherwise |

Pending is success, not an error. No error carries source or target text, a provider response or an exception message.

### Test substitute

```ts
import { createLocalisationSubstitute } from '@nuxt-layers/localisation/testing'
const substitute = createLocalisationSubstitute({ installationId, decide, sources, settings, now })
```

It offers the same operations, states, rules and errors in memory, with these controls: `advance(duration)`, `failPort(name, mode: 'reject' | 'unknown' | 'unavailable' | null)`, `failNext(operation, code)` and `events()`. It takes permissions, sources and settings as explicit test input, grants nothing by itself and refuses to start when `NODE_ENV` is `production`. It is never a fallback and never evidence of real persistence.

A hand-written double must also: keep tenants and accounts apart, including counts and exports; answer absent and hidden records with `not-found`; follow the state table and both conflict errors; enforce self-review and tier rules; and be able to produce every `unavailable`, `unknown` and `pending` outcome.

### Worked examples

Human translation with owner handoff:

```ts
const request = await localisation.requestTranslation(author, { operationKey, source, targetLocale: 'fr-FR', purpose: 'owner-candidate' })
// manager: assignJob → translator: submitCandidate → reviewer: decideReview({ decision: 'approve', candidateDigest, ... })
await localisation.requestHandoff(manager, { operationKey: handoffKey, candidateId, purpose: 'owner-candidate' })
// getHandoff: 'accepted' | 'rejected' | 'pending' | 'unknown'; publication stays the owner's act
```

Automated reading aid (machine mode, approved engine, low tier):

```ts
const resolved = await localisation.resolveTranslation(reader, { source, targetLocale: 'de-DE', purpose: 'reading-aid' })
if (resolved.ok && resolved.value.outcome === 'original') {
  await localisation.requestTranslation(reader, { operationKey, source, targetLocale: 'de-DE', purpose: 'reading-aid' })
}
// poll getJob, then show the candidate with its method, source language, limitations and a "Show original" control
```

Owner without a push port: review as above, then `exportResources({ model: 'candidates', format: 'xliff-2.1' })`; the owner imports it and its service calls `observeOwnerReceipt`.

## Permissions

Register `LOCALISATION_PERMISSIONS` (`{ name, risk }[]`) with your access provider and grant them in your own roles. Localisation defines no roles. Each is `localisation.` plus the suffix. `decide` is also asked for `localisation.public` (low): a source-authorised public read or request by someone who holds no role.

| Suffix | Risk | Allows |
|---|---|---|
| `read` | low | Reading the jobs, candidates and operations in scope; never the source itself |
| `request`, `cancel`, `feedback` | low | One's own requests, cancellations and feedback |
| `terminology.read`, `memory.read`, `coverage.read`, `reporting.read` | low | Reading those records |
| `translate` | medium | Submitting candidates for assigned work |
| `manage`, `feedback.manage` | medium | Listing, assigning and retrying jobs; triaging feedback |
| `review` | high | Deciding a candidate; qualification is verified separately |
| `handoff`, `terminology.manage`, `memory.manage` | high | Sending to owners; changing terminology and memory |
| `portability.manage`, `operate` | high | Import and export; installation or scoped operations, never content by itself |
| `policy.manage`, `privacy.manage` | critical | Settings and provider policy; restriction, hold and erasure |

Provider and policy changes, widening memory scope, sensitive exports and disposal, and high-tier approval need phishing-resistant authentication no older than 5 minutes. A tenant role never reaches another tenant; membership and hierarchy grant nothing by themselves. Revocation applies to existing handles, pending work, caches and exports.

## Screens

Optional. `extends: ['@nuxt-layers/localisation/nuxt']`, import its `tailwind.css` with `@nuxt-layers/ui`'s and Theme Manager's `presentation.css`, and compose the service as above. The layer mounts the HTTP handler and serves pages under `/localisation`.

| Configuration (`runtimeConfig.public.localisation`) | Default | Does |
|---|---|---|
| `presentation` | `true` | `false` registers no page, component or route |
| `pages.paths.overview`, `.jobs`, `.job`, `.terminology`, `.feedback`, `.coverage`, `.operations` | `/localisation`, `/localisation/jobs`, `/localisation/jobs/:id`, `/localisation/terminology`, `/localisation/feedback`, `/localisation/coverage`, `/localisation/operations` | Page locations |
| `signIn` | `/sign-in` | Linked when signed out |

`nitro.localisation.compose` names your server module whose default export returns the `createLocalisation` input.

| Page or component | Holds |
|---|---|
| Overview | Queue, coverage, review backlog, provider status and measured usage |
| Jobs and job | Create, assign, cancel, retry; source and target side by side, findings, versions, review and handoff |
| Terminology | Glossaries and memory: edit, activate, retire, suggest, promote, restrict, import and export |
| Feedback | Triage with the exact candidate; no publication |
| Coverage | Owner, resource and revision against languages: missing, stale, ready and separately published |
| Operations | Effective settings, providers, budgets, dependencies, uncertain attempts and handoffs, retention; no secret inputs |
| `<LocalisationReader :source :target-locale />` | Translate, choose language, pending and failed states, provenance, source language, Show original, limitations, rating and report; usable without the other pages |
| `useLocalisation()` | The client's operations as composables |

Wording is the en-GB `localisation.*` catalogue (`localisation.screen.*`, `.action.*`, `.field.*`, `.state.*`, `.risk.*`, `.method.*`, `.finding.*`, `.error.*`, `.help.*`, `.provenance.*`), overridden in `app.config.ts` under `localisation.messages`. A missing variant falls back to en-GB, never to machine translation. Help topics are `localisation.overview`, `.request`, `.reader`, `.review`, `.terminology`, `.memory`, `.feedback`, `.handoff`, `.coverage`, `.policy`, `.privacy`, `.operations` and `.integration`.

## Headless surface

A screen you draw yourself must still:

- take the caller only from the server, and decide nothing: every action is checked again on the server;
- show loading, empty, denied, unavailable, blocked, stale, partial, unknown and successful states, and tell a cancel request from a confirmed cancellation;
- mark machine and human provenance, source language and limitations, offer the original, and never present a candidate as authoritative or published;
- send `expectedRevision` and the `candidateDigest`, reloading on `revision-conflict`, and confirm destructive or consequential actions;
- clear entered and shown content when the signed-in person, tenant or group changes or access is revoked;
- escape all text, set `lang` and `dir` on source and target, and isolate bidirectional text;
- meet WCAG 2.2 AA with keyboard, touch and screen-reader use.

## Data protection, retention and accountability

Any segment, proposal or actor reference may be personal or confidential data. Protected text is encrypted through `protect` before storage; where policy forbids durable storage and no compliant manual workflow exists, the request is refused. Treat source, engine output, imports and feedback as hostile: no script or unsafe URL, no XML external entity, and no instruction in text is ever executed or followed.

Defaults: cached on-demand results 24 hours at most; completed reading aids 7 days; other job content, feedback and retired terminology or memory 90 days after closure; minimum operation evidence 365 days. A lawful hold or policy changes them. Withdrawal or restriction makes material unavailable at once, including cached copies; erasure removes content, cache and derived views and keeps only required evidence and content-free markers. A restored backup reapplies restrictions, erasures and owner changes before the service is ready.

An `EvidenceRecord` (`{ sourceEventId, action, actorId: string | null, scope, resource, policyRevision?, outcome, occurredAt, correlationId?, evidenceRefs? }`, never text) is captured durably for denied access, protected disclosure or export, provider dispatch, review decisions, terminology, memory or policy scope changes, handoff, erasure, holds and operator intervention, whether they succeed or fail.

Diagnostics go to the optional `diagnostics` port as `{ code, severity, component, correlationId?, resource?, count?, durationMs?, outcome? }`, without content: `localisation.job-delayed`, `.provider-unavailable`, `.owner-reconciliation-pending`, `.outbox-delayed` (warning); `.provider-outcome-unknown`, `.authority-unavailable`, `.storage-failed`, `.required-evidence-unavailable` (error); `.security-control-failed` (critical); `.validation-rejected`, `.recovery-completed` (info). Shared reports suppress groups smaller than five unless the caller may see the individual records.

## You will hit this

- With no `engines` port and no machine mode enabled, only human translation works; budget is zero until set, so paid work is refused.
- Anonymous reading needs the setting, the source owner's `allowAnonymousReading` and a public-source scope. An anonymous caller needs `abuseScope` and must keep the returned `handle`.
- A new source revision makes earlier approvals stale; request again.
- `ready` and an `accepted` handoff are not publication. Ask the owner.
- `not-found` also means "hidden from you".
- Never retry `outcome-unknown` or `handoff-unknown` with a new `operationKey`; reconcile.
- A reviewer with the role still needs qualification evidence for high-tier work, and cannot approve their own translation.
- Setting keys are kebab-case (`localisation.default-locale`).
- XLIFF imports keep codes and locale pairs; external entities, unresolved references and unsupported constructs are rejected, not dropped. Imported approvals are not current without evidence.
- CSV export prefixes any cell that begins with `=`, `+`, `-`, `@`, a tab or a carriage return with an apostrophe.
- A safety or moderation result never publishes anything, and a translation never removes a restriction on the original.
- Do not compose `referrals` where Moderation itself uses Localisation to translate its case communications, or where a chosen provider leads back to Localisation's moderation gate. The same applies to `reviewers` if Verification uses Localisation and waits on it.
- Selecting optional providers must not create a dependency cycle: compose Configuration without an Observability intake that depends back on Localisation, and Clock and Identity without reverse Configuration bindings.

## Versioning and acceptance

Changes within contract version 1 are additive. Consumers ignore unknown properties, event types and finding codes, and treat an unknown error code as the generic failure of its HTTP status. A breaking change takes a new contract version with a migration and a stated deprecation period. Stored data is migrated forward; a released migration is never edited.

An implementation claims this contract only with evidence that:

- a headless consumer without Nuxt composes it within 50 lines and completes request, assignment, translation, review and handoff from this document alone, with no engine;
- every operation checks schema, permission, current source scope, revision and idempotency, through both the service and HTTP;
- unqualified or self-review of high-tier work and prohibited transfers cannot succeed, and approved low-risk automation yields a labelled reading aid;
- a changed or withdrawn source invalidates use, including cache hits, and accepted, rejected and unknown handoffs stay separate from publication;
- negative tests show isolation across accounts, groups, tenants and installations, including counts, exports, workers and revoked rights, and hostile markup, XML, placeholders and oversized input are rejected;
- real PostgreSQL shows persistence, restart, lease recovery, interrupted dispatch, delayed outbox, expiry, erasure, hold and restore, with no silent repeat of unknown paid work;
- JSON, CSV and XLIFF round trips lose nothing silently, limits throttle explicitly and the latency targets are met;
- the optional screens complete every journey with real data, including failure states, keyboard, screen reader, right-to-left and responsive layouts, and disappear when turned off;
- a missing provider refuses the affected mode, the dependency graph has no cycle, and no substitute runs in operation.

## Open reconciliation

These are unresolved with other artefacts. The affected mode is unavailable until the owner's contract fits.

| Item | State |
|---|---|
| IAM | The published IAM Integration contract does not yet offer `resolveCaller` or `decide`. The shapes here follow ADR-0012 and its proposed target extension |
| Publisher | No revision-bound locale currentness, candidate acceptance or receipt operations; use export and `observeOwnerReceipt` once Publisher can supply a `SourceOwnerPort` |
| Integrations | Its published contract covers a Booking facet whose input cannot carry segments; remote engines wait for a compatible provider operation |
| Privacy, Legal Compliance | Published facets are not shaped for Localisation; the host adapts them to `constraints` |
| Verification, Content Security, Moderation, Workflow | No published contract. `reviewers`, `safety`, `referrals`, `procedures` and `applySourceAction` follow their conceptual designs and are reconciled when each publishes one |
| Moderation source registration | Localisation must be registered as a source owner of its candidates before `referrals` is used |
| Workflow requirement evidence | The host binds the designated policy authority to Workflow's requirement-evidence port; Localisation supplies only the subject |
| Audit | The producer source and evidence definitions must be registered before `evidence` is used |
| Source owners | Consumers that declare translation requests or handoffs have not yet published bindings to these operations |
| Configuration | Its settings have no organisation scope; organisation policy is applied at group scope |

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned records. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(7)`. Accept only `result.ok === true` with the requested supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.
