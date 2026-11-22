# Terminology service specification and execution plan

Status: **proposed**, 2026-11-22. This is a documentation-only addition. It neither implements a service nor imports a terminology dataset. Existing synthetic backend contracts, completed work and task dependency graphs remain intact; UI remains deferred.

## Purpose and ownership

Provide reliable procedure and diagnosis terminology lookup, version-aware validation and authorized catalog imports for clinical records, estimates, claims and migration. The engine, adapters, administration, REST/MCP access and deployment tooling remain free and open source under the project's software license. Paid offerings remain setup, hosting/managed operation and support only. Separately licensed terminology and external service charges are disclosed third-party costs, never CuspAtlas feature tiers.

B owns the terminology catalog and its reference contract alongside B-S4/B9; C owns clinical selection and signed history, A owns transport parity, and M owns source import reconciliation. Implement as a module behind the existing application policy layer and adapter ports, not a compulsory new microservice. Do not add another database requirement, direct agent SQL, a mandatory cloud provider, a model or a new runtime dependency through this plan.

## Requirements and acceptance identifiers

TERM identifiers below are acceptance requirements, not replacements for the existing workstream task identifiers.

### TERM-01: Separate software from content rights

Ship only the engine and clearly fictional terminology fixtures. Do not include licensed codes, descriptions, mappings, derived keyword lists or datasets in public Git, issues, build artifacts, browser bundles, CI output, demos or ordinary logs. The supplied local JavaScript catalog is not an approved source and must not be copied, executed, transformed into fixtures or committed. Its existence does not establish completeness, accuracy, edition or redistribution rights.

For every real catalog or provider, record source, publisher, edition, artifact digest, applicable terms, authorized deployment and users, permitted operations, expiry and responsible owner in a private rights manifest. Qualify use, hosting, display, redistribution, indexing, caching, exports, backups and derived search material separately, including any transmission to model providers. Self-hosted and managed deployments may require different permissions. A practice-supplied file, subscription or license does not automatically authorize CuspAtlas integration or hosting. Keep rights documents and secrets private; publish only non-sensitive qualification status and adapter documentation. The open-source software license does not relicense third-party content.

### TERM-02: Versioned identities and dates

Identify terminology by explicit code system, immutable catalog release and entry identifier; a code string alone is insufficient. Record publication date separately from applicability dates, entry validity interval and active/retired/superseded status. Validation takes the service date and required catalog edition; it never substitutes today's edition for a historical encounter. Report ambiguous or missing edition/date information instead of guessing. System mappings and replacement suggestions are versioned, sourced and separately licensed where required; they are not automatic clinical equivalences.

### TERM-03: Safe catalog import and activation

Accept bounded, schema-validated data formats through authorized import adapters; never evaluate uploaded JavaScript or run spreadsheet macros. Stage privately, verify source and rights, checksum and manifest, field formats, uniqueness within a release, dates, counts and conflicting definitions. Quarantine invalid imports with a minimized report. Review a version diff before atomic activation using expected versions and idempotency. Concurrent activation and retries must not produce partial or mixed catalogs. Preserve immutable previous releases; rolling back the default selector must not change existing clinical references. Verify publisher signatures when supplied through a qualified verification mechanism; a checksum alone is not proof of authenticity.

### TERM-04: Search that supports staff decisions

Offer exact identifier lookup and bounded, paginated text search with category/language/system/edition filters. Return the matched edition, applicability and provenance with each authorized result. Keep original practice aliases separate from official labels, tenant scoped and auditable; qualify rights for publisher-derived aliases. Rank exact matches clearly and filter noisy keyword matches. Do not silently select between ambiguous candidates. No bulk catalog exposure through search pagination where licensing or access policy disallows it. Search input can contain accidentally pasted patient information: minimize it, avoid raw query logging and do not forward it to external AI by default.

### TERM-05: Deterministic validation and claims boundaries

Distinguish a recognized entry valid on the service date from clinical coding appropriateness, documentation sufficiency, fee amount, payer coverage and payer acceptance. None implies the others. Keep fee schedules, benefit rules and claim readiness as separate versioned authorities. Validation returns explainable reasons such as unknown entry, wrong system, missing release/date or out-of-period use; unavailable/unlicensed content is not reported as an invalid clinical code. Replacement candidates require authorized review and must not overwrite the original selection.

Clinical workflows retain authorized staff/clinician accountability for coding. AI may retrieve qualified candidates or flag conflicts, with evidence and draft status; it cannot invent codes, infer a performed procedure from a keyword, establish medical necessity or silently change claim coding. Existing standing policies can submit an unchanged, validated claim; catalog activation cannot authorize a coding change or a new claim submission.

### TERM-06: Preserve historical meaning

Bind recorded clinical selections and claim versions to the exact catalog reference and validation basis, with a lawful display snapshot only where rights permit. Catalog updates must not mutate signed notes, completed procedures, accepted estimates or submitted claims. Correct through the existing amendment, replacement-claim and financial-reversal workflows as appropriate. Revalidation records a new result without overwriting old evidence. Define retention/display rights before activation: expiry must block unauthorized new use without silently erasing clinical/audit history. Where content cannot lawfully remain displayed, retain permitted references and a clear unavailable-content state under the approved retention arrangement; do not promise permanent descriptor rights. Clinical record retention and terminology entitlement need a documented compatible arrangement before real use.

### TERM-07: One secured operation surface

Proposed operations are catalog availability, bounded search, exact lookup, date/edition validation, import preview, import staging, activation, alias maintenance and permitted export. Names and schemas are finalized through A1/A3/A4 before implementation; this document asserts no live endpoint. UI, REST, MCP and workers call the same queries/commands. Read access does not confer import/activation authority. Derive tenant and actor from authentication, check catalog entitlement and role/resource policy server-side, and recheck at execution and replay. Scope private artifacts, caches, indexes, exports and jobs to the entitled deployment/tenant; use RLS and constraints independently. Never let unauthorized error detail reveal another tenant's catalog or license.

Use the shared refusal, audit, idempotency, optimistic-version and prepare/commit contracts for privileged changes. Distinguish missing configuration, provider outage, rights expiry and not-found results for authorized callers. Outages do not trigger unlicensed fallback or a switch to a different edition. Offline caches are allowed only when explicitly qualified; expose freshness and prevent silent new claim automation when required validation is unavailable. Audit version/source/operation metadata without copying licensed descriptions or raw patient text into logs.

### TERM-08: Migration and easy onboarding

Provide a capability-driven setup flow: select an authorized provider or private import, identify edition/rights, validate configuration with fictional/sample data permitted by that provider, preview changes, activate and show health/expiry with repair instructions. Distinguish synthetic, configured and qualified states. Credentials are protected secrets, not committed settings. The same setup and portability features are free in self-hosted and managed deployments; no CuspAtlas license key is required. Software runs with synthetic fixtures without buying a terminology subscription.

Migration preserves original source values, system, edition if known, service date and provenance in authorized private storage. Missing or conflicting information enters an owned reconciliation queue; never guess that an old code belongs to the newest release. Offer dry runs, explicit reviewed mappings, idempotent retries and reconciliation counts. Export clinical reference/provenance and lawful content without a paid software tier; do not leak restricted catalog data or silently omit unresolved fields. Explain any content-rights limitations in the export manifest before handover.

### TERM-09: Compatibility and rollout

Introduce references additively through reviewed, versioned shared contracts. Existing synthetic consumers and payloads must keep working during a documented compatibility window. Do not reinterpret a legacy bare string as a validated catalog entry or migrate historic records silently. Inventory current callers, prove old-client compatibility, stage/backfill only qualified mappings, and retain rollback until reconciliation passes. Do not change required request fields, shared enums or database shapes merely because this planning document exists.

Synthetic engine work can proceed without real terminology. B-S4 remains the existing rights gate for affected real use; this document does not close it or add a new prerequisite to unrelated completed backend work. Record targeted qualification questions rather than restarting broad research. UI remains a separately authorized later activity.

### TERM-10: Required evidence before feature acceptance

Use fictional code systems and identifiers with original descriptions in all public tests. Cover:

- Same identifier in different systems/releases, validity-date boundaries, unknown edition, ambiguous aliases, retired entries and historical encounters; no automatic replacement.
- Duplicate or conflicting import rows, executable payload rejection, oversized inputs, interrupted import, retry, concurrent activation, rollback and immutable old releases.
- Cross-tenant, wrong-role and revoked access through REST/MCP/workers, cached search, private storage and exports; queued jobs reauthorize and refusals reveal no unauthorized catalog metadata.
- Rights expiry, missing configuration and provider outage with distinct authorized results; no fabricated validation, unlicensed fallback or automated submission on an unresolved required check.
- Existing payload compatibility, additive migration dry runs, unresolved mappings, stable signed notes/claim versions and separate fee/coverage results.
- REST/MCP/domain result parity, bounded search and import performance under an agreed representative synthetic workload, and no licensed content or raw patient query text in fixtures, bundles, logs or public artifacts.

Evidence must name the tested commit, environment, fixture provenance, cases and results. Real provider acceptance additionally needs documented rights and qualified non-public tests using permitted data; synthetic success does not prove licensed integration or clinical correctness.

## Execution sequence for later authorized implementation

| Package | Owner and existing tasks | Deliverable and exit evidence |
| --- | --- | --- |
| 1. Contract and compatibility inventory | B-S4/B9 with A1/A3/A4 | TERM-01/02/07/09 contract, caller inventory, scoped rights manifest and refusal mapping. Synthetic contract work need not wait for a real license; real activation does. |
| 2. Synthetic catalog engine | B9 with A2/A6/A7 | TERM-02/03/04/05 search, lookup, validation and staged import; fictional fixtures, parity/isolation tests, no production dataset. |
| 3. Clinical and claim references | C9/C10/C11/C12/C14/C18 and B5/B6/B9/B10 | TERM-05/06/09 references, service-date validation and history proofs. Preserve separate clinical, fee, coverage and claim authorities. |
| 4. Deployment and migration adapters | M2/M3/M4/M6/M7/M9/M10 with A15 | TERM-01/07/08 private import/provider configuration, dry run, reconciliation, lawful export and recovery tests. |
| 5. Qualified activation | B-S4 and supported-release review | TERM-10 evidence plus actual deployment-specific rights, outage/expiry behavior, retention arrangement and operator ownership. No real clinical use until these existing release obligations are satisfied. |

Packages are incremental follow-on work within current workstreams, not claims that their existing implementation is incomplete or permission to replace it. Before coding, compare contracts against the then-current backend and assign an owner and scoped change set. Reuse current policy, audit, migration and adapter infrastructure. No UI, dependency installation, clinical schema change or data import is authorized by this documentation update.

## Source and evidence boundary

Proposed architecture and acceptance requirements above are CuspAtlas design decisions. The [ADA commercial licensing guidance](https://www.ada.org/publications/ada-store-products/licensing-for-commercial-users), checked 2026-11-22, states that its terminology is updated annually and that product/service use generally requires the applicable license except as permitted by law. This supports requiring a deployment-specific rights review; it is not an approval of any particular integration, license arrangement or redistribution. No licensed code entries or descriptions are reproduced here.
