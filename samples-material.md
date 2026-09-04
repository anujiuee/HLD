# SDE 3 Hiring-Manager Round — Samples & Materials Platform Rebuild

> **Candidate:** Anuj Arora (aarora11@wayfair.com) — Catalog / Product Grouping (PG)
> **Purpose:** A 30-minute deep-dive narrative + hard-grilling Q&A bank for a FAANG-level Senior/SDE-3 hiring-manager round.
> **Scope of my contribution:** The **backend (Product Grouping) side** of Wayfair's Materials & Samples platform modernization — the material write service (`catalog-material-service`), the read subgraph (`catalog-material-subgraph-api`), the reference-data DB change, and the sample-SKU streaming path.
> **Team coverage:** This doc also maps the **whole 4-engineer PG pod** (me, Shivam Garg, Pranay Venkat Battu, Darpana Sinha) so you can narrate the entire system and honestly attribute the parts you didn't personally build — see **§3.5–§3.6** and the teammate Q&A in **§10**.

---

## 0. How to use this document

- **Section 1–9** map 1:1 to the topics the panel asked you to cover. Read them top-to-bottom as a spoken narrative (~30 min).
- **Section 10** is the *hard-grilling* bank — expect 60–70% of the round to be interruptions and follow-ups. Rehearse these until the answers are reflexive.
- **Section 11** is a one-page "cheat sheet" to glance at right before the call.
- Every factual claim is backed by an internal source linked in **Section 12 (Evidence & Source Index)** so you can defend numbers if pushed.

**Framing advice for SDE-3:** the panel is not testing whether you *wrote code* — they assume that. They are testing (a) **judgment under ambiguity**, (b) **ownership of failure modes**, (c) **cross-team leverage**, and (d) whether you can reason about **correctness, consistency, and blast radius** at a system level. Anchor every answer in a *decision + tradeoff + consequence*, not a feature list.

---

## 1. What is the project? (30-second, 2-minute, and 5-minute versions)

### 1.1 The one-liner
> "I rebuilt the write and read backend for Wayfair's **Materials & Samples** platform, migrating it off a legacy PHP tool onto modern Java services with **strict data-parity guarantees**, so that suppliers can self-serve create/manage materials and orderable samples — a surface that drives **~10x higher conversion on sampled SKUs and ~$26M/yr**."

### 1.2 The 2-minute version
Wayfair sells furniture and home goods where customers can't touch the product. **Materials** (e.g., a fabric, a wood finish, a tile) and **Samples** (a physically orderable swatch shipped to the customer, or a digital swatch shown on the product page) close that confidence gap.

Historically this was powered by a legacy **Material Management Tool (MMT)** built in the **PHP monolith**. It was hard for suppliers to use, sample coverage was low, sample-SKU creation was unreliable, and — critically — the **material data shown on the product page frequently conflicted with the product's own data**, which erodes customer trust and hurts conversion.

The company ran a program (**S26 Samples Platform Rebuild**, epic `CPG-1560`, under the CDF 2.0 modernization `MTS-2226`) to modernize this into self-service tooling on Partner Home, backed by modern catalog services.

**My piece** was the **Product Grouping backend**: I built the **V2 material create/update service** (`POST/PUT /api/v2/materials`) that persists material data with *byte-for-byte parity* to the legacy PHP semantics, the **GraphQL read subgraph** (`getMaterialList` / `getMaterialById` / `getMaterialClasses`) that powers the new admin/supplier grids, the reference-data model change for sample classes, and the **Kafka event** that triggers downstream sample-SKU generation.

### 1.3 The 5-minute version (the "map")
There are four moving parts and I owned the two backend ones:

| Layer | System | Owner | My involvement |
|---|---|---|---|
| Frontend (Partner Home grids, PDP swatch card) | `sf-ui-web` / PMP | CT / Experiences | Consumer of my APIs |
| Orchestration | PMP (Product Management Platform) | Merch Tools | Contract partner |
| **Material write** | **`catalog-material-service` (Java/Spring, REST)** | **PG / me** | **Built V2 create/update parity** |
| **Material read** | **`catalog-material-subgraph-api` (Java, GraphQL federation subgraph)** | **PG / me** | **Built list/detail/classes queries** |
| Sample SKU creation | `sample-creation-compiler` + Kafka | PG (adjacent) | **Wrote the producer that feeds it** |
| Reference data | SQL Server `csn_product` | Data Foundations | **Added sample-class column + backfill** |

---

## 2. Business impact (lead with numbers, then mechanism)

**Why the company invested here:**

- **SKUs with orderable samples convert ~10x higher** than those without, and generate **~$26M annually**, with a **$772 return-purchase AOV** (customers who order a sample and come back spend a lot). *(Source: W27 Product Grouping Roadmap.)*
- **Digital swatches show a directionally higher CVR of ~8 bps.**
- The rebuild directly serves three measurable KRs on the parent epic `MTS-2226`:
  - **KR1:** Modernize **18 workflows** and migrate them to CDF 2.0.
  - **KR2:** **13 change types** surfaced in the supplier-facing audit trail.
  - **KR3:** Reduce **inbound non-media enrichment tickets per 10K products by 25%** (i.e., fewer manual support tickets because suppliers can self-serve).

**How my work ladders up to that:**
- Higher sample **coverage** requires reliable, bulk-capable create/update — my V2 service supports bulk (up to 10K rows) create/associate/update, which is what lets suppliers actually put samples on more SKUs.
- **Data-trust** (eliminating conflicting material vs. product data) is a *correctness* problem — my parity guarantees (metadata double-write, audit fingerprints) are precisely what keep the new pipe from silently drifting the catalog.
- **Fewer support tickets** = self-service that doesn't break. Reliable sample-SKU generation (the Kafka path) removes a whole class of "my sample won't generate" tickets.

> **Interview move:** when asked "what was *your* impact," don't claim the $26M as yours. Say: *"The platform's value is ~$26M; my contribution was making the write path trustworthy and the read path performant enough that we could safely migrate suppliers onto it without corrupting catalog data or losing sample coverage."* That's the SDE-3 framing — you own **enablement and risk reduction**, not the whole P&L.

---

## 3. Technical decisions & architecture

### 3.1 System context (who talks to whom)

```
                       ┌────────────────────────────┐
                       │  Partner Home / PMP (UI)   │  supplier & admin
                       └──────────────┬─────────────┘
                                      │ orchestrates
        ┌─────────────────────────────┼───────────────────────────────┐
        │ (1) create material         │ (2) validate+create sample     │ (3) associate variant (async)
        ▼                             ▼                                ▼
┌───────────────────┐        ┌─────────────────┐            ┌────────────────────┐
│ catalog-material- │        │ PA (Product     │            │ PG association API │
│ service (REST V2) │        │ Attribution)    │            │ (material↔sample)  │
│  MINE             │        │ + Universal     │            └────────────────────┘
└─────────┬─────────┘        │ Taxonomy valid. │
          │ writes           └─────────────────┘
          ▼
┌───────────────────────────────┐        post-commit, async
│ SQL Server  csn_product       │────────────────────────────► Kafka
│  tblMaterial / tblMaterial-   │      CreateSampleProductSkuEvent
│  Metadata / tblMaterialTag /  │      topic: samples_sku_creation_general
│  tblplMaterialType / joins    │                 │
└───────────────────────────────┘                 ▼
          ▲                              ┌───────────────────────┐
          │ reads (GraphQL)              │ sample-creation-      │
┌───────────────────────────────┐       │ compiler → SKU Gen    │
│ catalog-material-subgraph-api │       └───────────────────────┘
│  getMaterialList / ById /     │
│  getMaterialClasses   MINE    │◄──── federated by Storefront / catalog-offerings-subgraph
└───────────────────────────────┘
```

### 3.2 The key architectural decisions I made (and why)

**Decision 1 — Orchestration lives in PMP, not in my service.**
Material creation, sample creation (in PA), and variant association are three separate calls across three teams. We deliberately kept the **orchestration in PMP** (the caller) rather than building a distributed transaction/saga inside `catalog-material-service`.
- *Why:* the steps span service *and team* boundaries (PG owns material + association, PA owns sample validation/creation, Taxonomy owns schema validation). A backend-owned saga would have coupled release cadences and forced me to own compensating logic for systems I don't control.
- *Tradeoff:* PMP now carries orchestration complexity and partial-failure handling. We accepted that because PMP already owns the user-facing transaction and can surface partial states to the supplier.
- *Consequence:* my service is **idempotent and self-contained per call** — create is create, update is full-replace — and the "associate sample async" step is fire-and-forget from the material create.

**Decision 2 — "Double-write" the metadata to preserve legacy on-disk semantics.**
The single hardest correctness requirement: the legacy PHP wrote schema-tag answers into **two representations** — normalized tag rows (`tblMaterialTag` + enum join rows) **and** typed, denormalized columns (`tblMaterialMetadata.Mm*`). Downstream readers and reports depend on the typed `Mm*` columns.
- *Decision:* on every V2 create/update I **project schema-tag answers onto the typed `Mm*` columns** (via a `MaterialMetadataColumnProjector`) in the same transaction as the normalized write — mirroring PHP's `Upsert_Material_Metadata`, including its `ISNULL` preservation (only projected columns are touched; others are left intact).
- *Why not just drop the denormalized columns?* Because dozens of downstream consumers (reports, BigQuery ELT, other services) read them. Removing them was out of scope and would've been a massive coordinated migration. Parity first, cleanup later.

**Decision 3 — Sample-SKU trigger is an async Kafka event, fire-and-forget, gated by config.**
When a supplier marks a material orderable, a physical sample SKU must be generated downstream. I publish an Avro `CreateSampleProductSkuEvent` to `samples_sku_creation_general`, **keyed by parent SKU**, consumed by `sample-creation-compiler`.
- *Why async event, not a synchronous call?* SKU generation is slow, multi-step (localization, whitelabeling, SKU Gen), and *must not* block or fail the material write. Decoupling via Kafka gives durability + retry + backpressure isolation.
- *Why keyed by parent SKU?* Ordering/partitioning guarantee: all sample-creation events for the same parent land on the same partition and are processed in order, avoiding races between concurrent orderable-toggle events on the same product.
- *Why publish is "safe" (log-on-error, never throw)?* The material write already committed; a Kafka hiccup must not roll back a valid material or fail the supplier's request. So the producer logs and swallows — the event will be reconciled (see monitoring, §7).
- *Why gate on YAML config, not the Unleash feature-flag system?* This is a **deploy-time infra capability** (registers the Avro producer + schema-registry wiring), not a per-request business toggle. Config gating means the producer bean only materializes where the streaming infra is provisioned; Unleash would imply we could flip it per-request, which isn't the failure model we want for a Kafka producer.

**Decision 4 — Read model is a *separate* type from the federated `Material` entity.**
In the subgraph I introduced `MaterialItem` (+ `MaterialItemCursorConnection`) for the list/grid, distinct from the federated `Material` entity that another subgraph owns.
- *Why:* `Material` is a **federation entity** owned elsewhere; if I'd extended it, I'd have collided with Apollo's `no-type-entity-conversion` rule and coupled my grid to the entity's evolution. A separate list type keeps `materialsByMaterialIds` and entity resolution **unchanged** while I ship a rich, paginated grid.
- *Tradeoff:* some field duplication between `Material` and `MaterialItem`. Accepted for isolation.

**Decision 5 — Relay-style cursor pagination with field-level args, bounded page size.**
`getMaterialList` returns a cursor connection; pagination args (`first/after/last/before`) live on the field, `first`/`last` bounded `@Min(1) @Max(200)` and mutually exclusive (resolver-enforced).
- *Why cursor, not offset?* The grid runs over large catalog SQL Server tables with filters/sorts; offset pagination degrades and double-counts under concurrent writes. Cursors give stable pages.
- *Why the resolve-ids-then-hydrate pattern?* I first resolve a filtered, paginated **page of material IDs**, then hydrate them through the **existing `getMaterialById` DataLoaders + mapper**. This reuses battle-tested hydration paths (so existing behavior is untouched) and keeps the expensive filtering in one dynamic-SQL query.

**Decision 6 — View-scoped authorization (`SUPPLIER` vs `ADMIN`) enforced in the resolver + data layer.**
`supplierId` is **required iff `view = SUPPLIER`** and **must be omitted iff `view = ADMIN`** (resolver-rejected otherwise). Supplier view is scoped to that supplier's rows; admin view sees the Wayfair global library across suppliers.
- *Why enforce in data layer, not just UI:* this is tenant isolation — a supplier must never see another supplier's custom materials/samples. UI hiding is not security.

### 3.3 Data model (the tables I touched)

- `tblMaterial` — the material parent row (name, class, active flag, `MaterialDsID` audit fingerprint).
- `tblMaterialMetadata` — typed `Mm*` denormalized columns (the double-write target) + `MmDateModified`.
- `tblMaterialTag` (+ enum join rows) — normalized schema-tag answers.
- `tblplMaterialType` — reference/lookup for material classes. **I added `MtSampleClassName`** (nullable `nvarchar(200)`) + backfilled 7 existing rows and inserted 5 missing sample types, so `getMaterialClasses` can serve `MaterialClass.className`.
- `tbljoinMaterialSupplierPart` — supplier ↔ material part link, carries `IsOrderable`.
- `tblJoinMaterialSampleProduct` / `tblMaterialSampleSupplierPartTrigger` — sample ↔ product association and pending-sample trigger rows.
- `tblMaterialFile` — material media rows, carries `MfDsID` audit fingerprint.
- `tblSupplierMaterialNameOverride` — supplier display-name override (from schema tag 9006).

### 3.4 Tech stack
Java 11/17 · Spring Boot · Netflix DGS + Apollo Federation (GraphQL) · SQL Server (`JdbcTemplate` / `NamedParameterJdbcTemplate`) · Spring Kafka + Avro + Confluent Schema Registry · Aerospike (Storefront serving cache) · BigQuery (findability) · Micrometer/StatsD metrics · JUnit 5 + Mockito (98% JaCoCo gate) · Cursor Bugbot automated review.

---

## 3.5 The full team system map — who built what (so you can speak to the WHOLE platform)

> **Why this matters for the round:** at SDE-3 the panel will ask "how does the *read* path work?" or "how does a sample actually get created end-to-end?" — even if you personally built the write path. You must be able to narrate the **whole system** and then say *"that specific piece was owned by \<teammate\>, I owned the interface to it."* That signals system ownership + honesty. Below is who built what, so you're never caught flat.

The whole Samples Platform backend lives in **three repos** and **four runtime surfaces**, built by a 4-engineer PG pod (plus PM/EM/leads):

| Engineer | Their slice of the system | Key artifacts |
|---|---|---|
| **Anuj Arora (you)** | **V2 create/update parity internals** + **materials read grid** (`getMaterialList`/`getMaterialClasses`) + **sample-SKU Kafka producer** + sample-class reference data | `catalog-material-service` PR #189; `catalog-material-subgraph-api` PR #75/#79; db PR #33417 |
| **Shivam Garg** | **The V2 bulk write controllers & orchestration** + **DB migration backbone** (stored procs, tables, backfills) + error catalog | `MaterialControllerV2` / `SamplesControllerV2`; bulk services (associate/disassociate/orderable/notify-available, `CPG-1815`); DB migration `CPG-1957/1958`; `ErrorUtils` (CMS0xx); backfill repos |
| **Pranay Venkat Battu** | **The read/serving subgraph** (`getMaterialById`, material-by-sample-id) + **sample-create validation (V2)** + **sample findability** + **Storefront serving** (`sampleAndSwatchProductsByMplv`) + market-context | subgraph PRs #80/#83/#101/#187; material-service PRs #238/#290/#299/#333/#368; contract docs |
| **Darpana Sinha** | **The materials RFC / system design** + **async serving jobs** (Job 3 Aerospike warming) + **material↔sample association pipeline** (streaming consumer) + **MPL/MPLV CDF-compat** | Materials RFC; `JobsMaterial(Non)SampleRepository`; `MaterialSampleAssociationRepository`; Aerospike warming PR #212; `CPG-1845` |

**The four runtime surfaces:**
1. **`catalog-material-service` (REST write)** — bulk create/update/associate/notify. *Shivam* = controllers + bulk orchestration; *you* = create/update parity internals + sample-SKU event; *Pranay* = sample-create validation.
2. **`catalog-material-subgraph-api` (GraphQL read/serving)** — *you* = admin/supplier grid (`getMaterialList`/`getMaterialClasses`); *Pranay* = detail + Storefront `sampleAndSwatchProductsByMplv` + findability + market-context; *Darpana* = MPL/MPLV fallback repositories.
3. **`material-service-jobs` (async cache warming)** — *Darpana* = Job 3 `MaterialDetailsRefreshService` warms **Aerospike** (`mplv_listing_samples`, `mplv_choice_material`) with **BigQuery findability** gating, so the PDP reads are fast.
4. **`material-service-streaming` (event pipeline)** — *you* = producer that fires `CreateSampleProductSkuEvent`; *Darpana* = consumer/association repo that writes material↔sample links into `tbljoinMaterialSampleProduct`.

### 3.6 End-to-end lifecycle of a sample (the "money" whiteboard — memorize this)

This is the single most impressive thing you can draw. It ties everyone's work into one story and shows you understand the system beyond your commits.

```
 SUPPLIER marks a material "orderable" in Partner Home (PMP)
        │
        ▼  POST /api/v2/materials  (bulk)         ┌──────────────────────────────────────┐
 ┌─────────────────────────┐  Shivam: controller  │  Two kinds of sample:                 │
 │ catalog-material-service│  + bulk orchestration │  • MATERIAL sample (1:many) e.g. a    │
 │  (REST WRITE)           │  You: create/update   │    sofa in 12 fabric options          │
 │                         │  parity + Mm* + audit │  • NON-MATERIAL sample (1:1) e.g. a   │
 └───────────┬─────────────┘  Pranay: sample       │    cabinet knob in 3 finishes         │
             │                validation (CMS06x)   └──────────────────────────────────────┘
             │ (1) commit material row (SQL Server csn_product)
             │ (2) post-commit, YOU publish  ── Avro CreateSampleProductSkuEvent, key=parentSku ──►  Kafka
             ▼                                                                                  samples_sku_creation_general
   ┌───────────────────────────┐
   │ sample-creation-compiler  │  builds & submits the Sample SKU to SKU Gen (localization, whitelabeling)
   └───────────┬───────────────┘
               │ (3) "sample created" event comes back
               ▼
   ┌────────────────────────────────────────┐  Darpana: streaming consumer
   │ catalog-material-service (STREAMING)    │  writes material↔sample link →
   │  MaterialSampleAssociationRepository    │  tbljoinMaterialSampleProduct (MaterialID, SampleSKU, SupplierID)
   └───────────┬────────────────────────────┘
               │ (4) async refresh
               ▼
   ┌────────────────────────────────────────┐  Darpana: Job 3 MaterialDetailsRefreshService
   │ material-service-jobs (WARMING)         │  gates on BigQuery findability, writes Aerospike:
   │                                         │  mplv_listing_samples / mplv_choice_material
   └───────────┬────────────────────────────┘
               │ (5) Storefront reads
               ▼
   ┌────────────────────────────────────────┐  Pranay: sampleAndSwatchProductsByMplv (findability-filtered)
   │ catalog-material-subgraph-api (SERVING) │  federated into Storefront → PDP swatch/sample card
   └────────────────────────────────────────┘
        ▲
        │  Separately, Admins/Suppliers view/manage the grid:
        └── getMaterialList / getMaterialById / getMaterialClasses  (YOU + Pranay)
```

**One-sentence narration:** *"A supplier toggles orderable → my service commits the material and fires a keyed Kafka event → the compiler mints the Sample SKU → the association event comes back and Darpana's consumer writes the material↔sample link → Darpana's job warms Aerospike with a BigQuery findability gate → Pranay's Storefront query serves the swatch on the PDP. Admin/supplier management grids are served by my `getMaterialList`. Every write is audited through UCT."*

### 3.7 Two concepts the panel will probe — know them cold
- **Material sample (1:many) vs non-material sample (1:1).** A *material* sample is a swatch tied to a catalog **Material** shared across many product options (a sofa's 12 fabrics → one fabric material → one sample reused). A *non-material* sample is a standalone 1:1 sample with no Material behind it (cabinet knob finishes). This distinction drives *everything* downstream: different tables (`tbljoinMaterialSampleProduct` vs `tbljoinMPLVSampleOptionMapping` / `tblSampleProductOptionParentProductOptionMapping`), different repositories, different join strategies (INNER vs LEFT JOIN), and different PDP rendering (material samples get the material-details card; non-material samples don't).
- **MPL / MPLV & CDF 2.0.** MPL = MarketplaceListing, MPLV = MarketplaceListingVariant — the modern CDF 2.0 product identifiers replacing legacy SKU/option ids. A large slice of the team's work (`CPG-1845/1957/1958/1959`, the MPLV backfill jobs, `tbljoinMaterialSampleVariant.SampleMplvID`) was making the material↔sample joins **MPL/MPLV-compatible** so this platform survives the Jan-'27 CDF write-cutover. If asked "what is CDF 2.0," say: *"Wayfair's re-platforming of the catalog data foundation; our job was to make sample/material associations addressable by MPL/MPLV and dual-safe through the cutover."*

---

## 4. Cross-team collaboration (the SDE-3 differentiator)

This program had **10+ dependencies across 8+ teams**. My job was as much *contract negotiation and unblocking* as coding.

| Team / Person | What I needed from / gave them |
|---|---|
| **PMP / Merch Tools** (Vishwanath — dev lead, Abhishek — EM) | Negotiated the `POST/PUT /api/v2/materials` request contract and the orchestration sequence; agreed supplier display name flows via schema tag **9006**, not a top-level field. |
| **PA / Catalog Core** (Rakshit Shetty) | Sample creation + validation lives in PA; I aligned the create handshake (material created first → PA validates+creates sample → PG associates async). |
| **Catalog Grouping** (Druhin Bala) | Confirmed schema-tag storage ownership (material questions saved in PG CMS; sample questions via Universal Taxonomy). |
| **Catalog Transformation** (Rahul Tiwari) | Auto-propagation of material tag changes to product tags + keeping tags in sync. |
| **Permissions / ARA** (Ramji Srinadhu) | Content-Keeper + ARA permission checks and change-logging for material/sample writes. |
| **Data Eng / UCT** (Balu Nimmagadda) | Universal Change Tracking so every write is auditable (KR2). |
| **Media / DAM** (Shubham Jain; Jennifer Rajaseharan, David Ellinger) | Media resource-ID resolution + the JDBC **Media Change Request (MCR)** flow for supplier image uploads. |
| **PG API** (Shivam Garg) | Split of work — he took material-classes API; I took list/detail + V2 write. |
| **Data Foundations / DBRE** (PLATSOPS) | Drove the production DB schema change (`tblplMaterialType`) through the DBA review + deploy-freeze process. |
| **Product** (Tucker Whitcomb, Adithya, Pratik Singh) | Requirement clarifications; I fed back technical constraints (e.g., 1 sample per supplier-per-market-per-material). |

> **Story to tell:** the **"supplier material name via tag 9006"** decision. PMP initially wanted a top-level `supplierMaterialName` field on the request. I pushed back because it would have created a *second source of truth* for a value that already exists as a schema-tag answer, guaranteeing eventual drift. We aligned on deriving it from the `material_name` (9006) answer and persisting to `tblSupplierMaterialNameOverride`. This is a small decision that shows **you optimize for data integrity over local convenience** — exactly the SDE-3 signal.

---

## 5. Important factors / constraints I had to design around

- **Zero-drift parity is non-negotiable.** The whole rebuild is worthless if the new pipe corrupts the catalog. Every acceptance criterion was written as "same on-disk semantics as legacy PHP/MMT."
- **Deploy freezes / central lock.** The DB change landed during a code-freeze; I had to route it through PLATSOPS, get DBA + code-owner approval, and mark it self-service-deploy eligible (<60s execution).
- **Replication-aware.** `tblplMaterialType` is a replicated table — any change has downstream replication implications, so it had to be additive/nullable.
- **Bulk scale.** Suppliers create/associate **up to 10K rows at a time**; per-item failures must not abort the whole batch.
- **Market context.** Materials/samples are market-aware (WFUS/WFUK, one sample per supplier per market per material). Reads must honor `marketContext` or fall back to market-agnostic.
- **Backward compatibility.** Existing federation queries (`materialsByMaterialIds`) and `getMaterialById` behavior had to stay byte-identical while I added the list surface.

---

## 6. Deep-dive: the technical aspects (be ready to whiteboard these)

### 6.1 The V2 create path (`POST /api/v2/materials`)
1. Validate input (incl. **CMS004 NAME_GLOBAL** duplicate detection — reject if `MaterialName` already exists in `tblMaterial`).
2. In one transaction:
   - Insert `tblMaterial` with **`MaterialDsID`** bound from a **pre-resolved data-source id** (`spGetDataSourceId`); admin/library/invalid-actor paths bind `NULL`; resolver failures **warn-and-continue** (best-effort, never block a valid create).
   - **Double-write metadata:** write normalized `tblMaterialTag`/enum join rows **and** project onto typed `tblMaterialMetadata.Mm*` columns.
   - Bind **`MfDsID`** on `tblMaterialFile` rows the same way.
   - If supplier + orderable: insert `tbljoinMaterialSupplierPart` with `IsOrderable=1`, `SupplierPartNumber=NULL`.
3. **Post-commit** (outside the txn):
   - For supplier, non-admin creates with an image: run the **JDBC MCR flow** (pending material row + submitted state).
   - For orderable supplier creates: **publish the sample-SKU Kafka event** (config-gated).

### 6.2 The V2 update path (`PUT /api/v2/materials`) — full-replace
- Full-replace rewrites `tblMaterialFile` and tag rows; projects `Mm*` with **PHP `ISNULL` preservation**.
- **Stamps `tblMaterial.MaterialDateModified` on every successful update** (legacy only stamped `MmDateModified`, leaving parent/metadata audit columns out of lock-step — I fixed that).
- **`CMS050` handling:** if the parent `tblMaterial` row **disappeared between validate and persist** (e.g., deleted concurrently), the JDBC update returns row-count 0 → I raise `MaterialNotFoundV2Exception` → transaction rolls back → mapped to **per-item `CMS050`**, not a whole-batch `CMS500`.
- **Guard against silent NULL overwrite:** `buildPayload` throws `IllegalStateException` if `materialDisplayIreId` is null, because a full-replace UPDATE would otherwise NULL the image column.
- **Per-item try/catch** around payload build so one bad row → per-item `CMS500`, not a batch abort.

### 6.3 The read path (`getMaterialList`)
- Dynamic SQL in `MaterialListDatabaseRepository`: class scope, view rules (ADMIN vs SUPPLIER), filters (material id, exact name, sample id / sample supplier part number incl. trigger-table matches, manufacturer question tokens 9007/9001), multi-field sort (incl. supplier-scoped orderability and part-number counts), forward/backward relay cursors.
- Then hydrate IDs via existing DataLoaders + `MaterialItemMapper` → `MaterialItemCursorConnection`.
- Well-known `questionToken`s: `2001`=material name, `2002`=material class, `2003`=manufacturer id, `2004`=manufacturer part number.

### 6.4 The Kafka producer (be ready to recite this)
```java
// Publishes CreateSampleProductSkuEvent to samples_sku_creation_general, keyed by parentSku.
// Fire-and-forget: logs on failure, never throws (material write already committed).
kafkaTemplate.send(topic, parentSku, event)
    .completable()
    .whenComplete((result, error) -> {
        if (error != null) { log.error("[Streaming/SampleSkuCreation] Failed to publish ...", error); return; }
        log.info("[Streaming/SampleSkuCreation] Published | partition={} offset={}", ...);
    });
```
- Bean is `@ConditionalOnBean` on the Kafka template → only wired where streaming infra exists.
- Publish is gated on **orderable + supplier** (mirrors PHP `add_new_material` / bulk-CSV `save_material_basic_info` semantics — I aligned V2 bulk PUT to the CSV bulk path, not the single-record path).

---

## 7. Monitoring & support

- **Structured logging (SLF4J):** every streaming publish logs a tagged line `[Streaming/SampleSkuCreation] Publishing/Published/Failed | topic … supplierId … parentSku … materialId … partition … offset`. Because publish is fire-and-forget, **the error log is the tripwire** — a spike there means downstream sample generation is being missed.
- **`#sample-skugen-errors` Slack channel** is the existing operational signal for sample-generation failures (a known legacy pain point was that this channel *wasn't* alerting on 1:many failures — part of what the rebuild addresses).
- **Metrics:** Micrometer/StatsD (disabled in unit tests); Datadog APM tracing across the service with Kafka trace propagation.
- **DB-change monitoring:** the production `tblplMaterialType` deploy explicitly instructed monitoring via **Kibana / Solarwinds / Grafana** post-deploy, with an additive/nullable column chosen specifically to keep rollback trivial.
- **Quality gates as prevention:** **98% JaCoCo** coverage threshold on the create/update services (DsID binding, metadata projection, MCR, sample-SKU paths all covered), plus **Cursor Bugbot** automated review on every PR — which actually caught real issues (see §8).
- **Auditability (UCT):** every write flows through Universal Change Tracking with a structured reason code, which is both a support tool and KR2 itself.

---

## 8. What the *actual issue* was, and what we fixed

There are **two "issues"** you can talk about — pick based on how the panel steers. The first is the **program-level problem**; the second is a **concrete bug class I personally caught and fixed**. Have both.

### 8.1 The program-level issue (business + system)
**Symptoms:**
- Legacy PHP MMT was hard to use → **low sample/material coverage** → lost conversion.
- **Conflicting material vs. product data on the PDP** → eroded customer trust.
- **Unreliable sample-SKU generation** — the canonical supplier complaint: *"My material (1:many) SKU won't generate a sample and `#sample-skugen-errors` isn't alerting me there's an error — sometimes I fix it by unchecking 'orderable', saving, re-checking, and saving again."* That "toggle it off and on" workaround is a screaming sign of a broken, unobservable event pipeline.
- High **manual support-ticket volume** (KR3 targets a 25% reduction).

**Root cause:** the write path was a PHP monolith with implicit, undocumented on-disk semantics (dual metadata representation, audit fingerprints, best-effort side-effects) and a fragile, silent sample-generation trigger.

**Fixes I implemented:**
- Rebuilt create/update as a **modern, transactional, test-covered Java service** with **explicit parity** to every legacy semantic (metadata double-write, DsID/MfDsID audit binding, supplier-orderable link, MCR).
- Replaced the fragile sample trigger with a **durable, observable Kafka event** (keyed, logged, config-gated) so "won't generate" becomes a visible, retryable, ordered event instead of a silent PHP side-effect.
- Added the **reference-data (`MtSampleClassName`)** so the new grids can actually render sample classes.
- Built the **read grids** so suppliers/admins can *see* their materials/samples state (the thing that previously required BigQuery access).

### 8.2 The concrete bug class I fixed (great for "tell me about a hard bug")
During V2 hardening, the risk was **silent data drift** — the rewrite could *look* correct but quietly corrupt the catalog. Specific defects I found and fixed:

1. **Parent/metadata audit columns out of lock-step.** Legacy only stamped `MmDateModified` on update, never `MaterialDateModified`. → I bound `:materialDateModified` in `UPDATE_MATERIAL_V2` so both stamp together. *Why it matters:* downstream change-detection keys off the parent timestamp; a stale parent timestamp = missed change propagation.

2. **Silent NULL overwrite on full-replace.** If image validation passed but `materialDisplayIreId` resolved null, the full-replace UPDATE would blank `MaterialDisplayIreID`. → fail-fast `IllegalStateException` in `buildPayload`.

3. **Wrong error + no rollback on concurrent delete.** If the material was deleted between validate and persist, the old code would surface a generic `CMS500` and could leave a partial state. → row-count-0 detection → `MaterialNotFoundV2Exception` → rollback → per-item `CMS050`.

4. **Bugbot-caught scoping bugs in the read filters** (I fixed these before merge):
   - `sampleId`/`sampleSupplierPartNumber` filters in SUPPLIER view matched **any supplier's** trigger/sample rows → a library material could leak in from another supplier's link. Fixed the join to constrain `MaterialID` + `SupplierID`.
   - "Trigger status hides available samples": once any PENDING/UNAVAILABLE trigger row existed for a material, step-two skipped **all** AVAILABLE samples for that material → suppressed valid samples. Fixed to suppress only the matching trigger key.
   - `Missing backfill for existing rows` in the DB script (Bugbot flagged that 5 sample-class IDs relied solely on a guarded INSERT and would be skipped if a row already existed) → I verified via BigQuery those IDs don't exist and added explicit `MtID` inserts.

> **This is your strongest SDE-3 story.** It shows you think in **failure modes and consistency**, you use tooling (Bugbot) but **verify with data (BigQuery)** rather than trusting it blindly, and you distinguish **per-item vs. per-batch** blast radius.

---

## 9. The 30-minute delivery plan (timeboxed)

| Time | Section | What you say |
|---|---|---|
| 0:00–2:00 | Project (§1) | One-liner + the four-layer map; state clearly which two layers were yours. |
| 2:00–5:00 | Business impact (§2) | Lead with 10x CVR / $26M / KRs; frame your part as enablement + risk reduction. |
| 5:00–12:00 | Architecture & decisions (§3) | Whiteboard the context diagram; walk Decisions 1–6 as *decision → tradeoff → consequence*. |
| 12:00–16:00 | Cross-team (§4) | Tell the tag-9006 story; show the dependency map. |
| 16:00–23:00 | Technical deep-dive (§6) | Create path, then full-replace update, then read hydration, then the producer. |
| 23:00–26:00 | The issue & fixes (§8) | Program issue in 60s, then the audit-lockstep + scoping bug stories. |
| 26:00–29:00 | Monitoring (§7) | Fire-and-forget logging as the tripwire; 98% coverage + Bugbot as prevention. |
| 29:00–30:00 | Close | "Net: we moved a fragile PHP surface onto a trustworthy, observable, self-service platform without drifting the catalog — protecting a ~$26M conversion driver." |

---

## 9.5 How to *say* it — word-for-word verbal scripts

> Read these aloud 3–4 times. The goal is not to memorize verbatim, but to internalize the **rhythm**: *claim → mechanism → tradeoff → number*. Keep sentences short. Pause after the number.

**Opening (when they say "tell me about a project you're proud of"):**
> "I'll talk about the **Samples & Materials platform rebuild**. Wayfair sells products people can't touch, so **samples and swatches** are how customers build confidence to buy — and SKUs with orderable samples convert about **10x higher** and drive roughly **$26 million a year**. The problem was that this ran on a legacy PHP tool that was fragile, hard for suppliers to use, and frequently showed material data that conflicted with the product. I was one of four backend engineers who rebuilt it on modern Java services. I personally owned the **write-path parity** and the **materials read grid**. Let me give you the system first, then go deep on my part — stop me wherever you want to drill."

**When they ask "what exactly did YOU do" (be crisp, don't inflate):**
> "Three things. **One**, I built the V2 create and update path — `POST` and `PUT /api/v2/materials` — with strict *parity* to the legacy PHP, meaning the exact same on-disk writes: a denormalized metadata double-write, audit fingerprints, and supplier links. **Two**, I built the GraphQL read grid — `getMaterialList` — that powers the admin and supplier material screens, with cursor pagination and tenant-scoped views. **Three**, I built the Kafka producer that triggers downstream sample-SKU generation when a supplier marks a material orderable. My teammates owned the bulk controllers, the Storefront serving path, and the async cache-warming — I can walk through any of those too."

**When they ask "how does a sample get created end-to-end" (draw §3.6):**
> "Supplier marks a material orderable. My service commits the material row, then *post-commit* I publish an Avro event keyed by parent SKU to a Kafka topic. A downstream compiler mints the actual Sample SKU. When that succeeds, an event comes back and our streaming consumer writes the material-to-sample link into a join table. A batch job then warms an Aerospike cache — but only for samples that pass a BigQuery *findability* check — and finally the Storefront GraphQL query serves the swatch on the product page. It's an event-driven pipeline precisely because SKU generation is slow and must never block or fail a valid material write."

**The single best line to signal seniority (use it once, deliberately):**
> "The hard part here wasn't writing features — it was guaranteeing we could move suppliers onto a new pipe **without silently drifting the catalog**. So I treated it as a *correctness and blast-radius* problem: everything is per-item, transactional, and audited, and the one genuinely lossy edge — the async publish — is observable and replayable, which was a conscious choice, not an accident."

**When you don't know something a teammate built (say this, never bluff):**
> "That specific piece — \[e.g., the Aerospike warming job / the findability gate\] — was owned by \[Darpana / Pranay\]. I owned the interface to it, so I can tell you the contract and how it fits, but I'd be guessing on the internal implementation and I don't want to do that. What I *can* tell you is …"
> *(Panels respect this enormously at SDE-3. Bluffing is the fastest way to fail.)*

**Closing (last 60 seconds):**
> "Net: we took a fragile, unobservable PHP surface and turned it into a transactional, event-driven, parity-guaranteed platform — protecting a ~$26M conversion driver and cutting the manual support tickets that suppliers used to file. If I did it again I'd start with a transactional outbox on day one, because that's the one edge where the current design can under-deliver."

**Delivery mechanics (say these to yourself before the call):**
- **Slow down on numbers.** "Ten. Times. Higher." beats a rushed sentence.
- **Lead with the decision, not the code.** "We chose X over Y because Z" — every time.
- **Invite interruption.** "Stop me wherever" makes it a conversation, which reads as confidence.
- **When grilled, restate the question first.** Buys 2 seconds and shows you understood: *"So you're asking what happens if the Kafka publish fails after commit — right."*
- **Never say "it just works" or "someone else handled that."** Say who owned it and what the contract was.

---

## 10. Hard-grilling Q&A bank (rehearse until reflexive)

### Consistency & correctness
**Q: You "double-write" normalized tags and denormalized `Mm*` columns. Isn't that a consistency risk?**
> Both writes happen in the **same DB transaction**, so they commit atomically — there's no window where one exists without the other. The reason both exist at all is legacy: downstream consumers read the typed columns while the app logic reads the normalized rows. Long-term the right move is to collapse to one representation and build a projection/materialized view, but that's a coordinated migration across many readers; parity-first was the correct sequencing to de-risk the supplier cutover.

**Q: What if the post-commit Kafka publish fails after the material committed? Now you have an orderable material with no sample SKU.**
> Correct, and that's an accepted, *recoverable* state, not a corrupt one. Three defenses: (1) we log an error line that's alertable; (2) the event is keyed by parent SKU so a reconciliation/replay job can re-emit deterministically; (3) the supplier's material is still valid and editable. The alternative — rolling back a valid material because Kafka blipped — is worse. If the panel pushes, I'd propose a **transactional outbox**: write the event to an outbox table in the same txn and have a relay publish it, which upgrades "at-most-once with logging" to "at-least-once with durability." That's the natural next iteration.

**Q: At-least-once Kafka means the consumer can get duplicates. How is that handled?**
> Consumers must be idempotent on `(parentSku, materialId, supplierId)`. Keying by parent SKU also serializes events per product so a retry can't interleave with a newer toggle. The compiler's `post-creation` step already no-ops if the SKU isn't a sample, which is a second idempotency guard.

**Q: You detect concurrent delete via row-count 0 and roll back. Why not just lock the row (SELECT ... FOR UPDATE) up front?**
> Two reasons. First, this is a **full-replace** path already inside a transaction, so the UPDATE's row count is a free, race-proof signal — an explicit lock adds contention on a hot catalog table for no extra safety. Second, holding a lock across the validate→persist window would widen the critical section and hurt the 10K-row bulk throughput. Detect-and-rollback with a precise per-item `CMS050` gives the caller an actionable, retryable error without global lock contention.

### Scale & performance
**Q: `getMaterialList` runs dynamic SQL with many optional filters over big catalog tables. How do you keep it fast?**
> The query resolves only a **page of IDs** first (bounded ≤200), with indexed predicates on class/view/supplier and cursor keyset pagination — no offset scans. Hydration is then O(page size) through DataLoaders that **batch** the by-ID lookups, so there's no N+1. The heavy filtering is one query; hydration is a bounded, batched second phase. If a specific filter (e.g., partial-text search on part number) is slow, that's a targeted index / search-infra problem — and in fact "partial search infra" is a tracked Phase-2 item precisely because we didn't want to bolt a slow `LIKE '%...%'` onto the hot path.

**Q: Cursor pagination — how do you guarantee stable pages under concurrent inserts?**
> Keyset cursors encode the sort key(s) + a tiebreaker (`MATERIAL_ID`), so a page is "rows after this (sortKey, id)". Inserts/deletes elsewhere don't shift a page the way `OFFSET` would. `first`/`last` are mutually exclusive and bounded so a client can't request an unbounded scan.

**Q: DataLoaders prevent N+1 within a request — but the list can still fan out to multiple sub-queries (samples, supplier parts, tags). How bad is that?**
> Each is a **batched** load keyed by the page's material IDs — so it's a fixed, small number of batched round-trips per page (tags, samples, supplier parts), not per-row. That's the whole point of resolving IDs first: everything downstream is a set operation over ≤200 ids.

### Design tradeoffs
**Q: Why REST for writes but GraphQL for reads? Inconsistent.**
> Deliberate. Writes are **command-style**, bulk, transactional, and consumed by one orchestrator (PMP) — REST with explicit status codes (`CMS004/050/500`) models that cleanly and integrates with the existing bulk/import pipeline. Reads are **federated** — Storefront and catalog-offerings compose material data with product/pricing/media from other subgraphs, which is exactly what GraphQL federation is for. Matching the protocol to the consumption pattern beats forcing uniformity.

**Q: Why not put orchestration in your service as a saga? You'd own the correctness end-to-end.**
> Because the saga spans **three teams' services** (PG material, PA sample, Taxonomy validation) with independent release cadences and failure semantics. Owning a cross-team saga means owning compensations for systems I don't control and coupling my deploys to theirs. PMP already owns the user transaction and can present partial state to the supplier, so orchestration belongs there. I kept my service **idempotent and self-contained** so it's a reliable *participant*. If we later needed stronger guarantees, I'd formalize it as an orchestration service with an outbox, not smear it into the material CRUD service.

**Q: The `MtSampleClassName` change edited a replicated production reference table during a code freeze. Justify the risk.**
> It's an **additive, nullable** column — no rewrite of existing rows' shape, trivial rollback, replication-safe. I sequenced it *before* the subgraph that reads it so there's no window where the API expects a column that doesn't exist. I verified the 5 new class IDs didn't already exist via BigQuery (rather than trusting the guarded INSERT), routed it through PLATSOPS/DBA review, and it was marked self-service-deploy eligible (<60s). Bugbot even caught a backfill edge case, which I closed with explicit `MtID` inserts. That's about as low-risk as a prod reference-data change gets.

### Ownership / failure
**Q: Something breaks in prod — orderable materials aren't getting sample SKUs. Walk me through your response.**
> (1) Confirm blast radius: query `tbljoinMaterialSupplierPart` for orderable materials with no corresponding sample and quantify. (2) Check the `[Streaming/SampleSkuCreation] Failed` error logs and `#sample-skugen-errors` to localize — producer-side (my service), broker, or consumer (`sample-creation-compiler`)? (3) If producer: is the `@ConditionalOnBean` producer even wired in that env, and is the config flag on? A common cause is the streaming infra not provisioned. (4) Mitigate by **replaying** — because events are keyed and idempotent I can re-emit for the affected parent SKUs from a backfill query. (5) Post-incident: this is exactly the case for the **transactional outbox** upgrade so a broker blip self-heals.

**Q: How do you know your parity is actually correct and not just "passes tests"?**
> Three layers: (1) unit tests at 98% coverage specifically asserting DsID binding, `Mm*` projection with ISNULL preservation, MCR, and sample paths; (2) I diffed on-disk results against the legacy PHP behavior in dev (`SQLPRODUCT.dev → csn_product`) for representative cases; (3) UCT/audit gives a production comparison signal. Tests prove *my* invariants; the dev diff proves *parity with PHP*; audit proves it in prod. If I wanted more assurance I'd run a shadow/dual-write comparison during cutover.

### System-level (parts teammates built — you must still explain them)
**Q: How does the read/serving path actually get a swatch onto the product page fast?**
> Storefront can't hit SQL Server on every PDP render, so there's an **Aerospike** cache warmed by an async job (`material-service-jobs`, Job 3 `MaterialDetailsRefreshService`). It writes cache shapes like `mplv_listing_samples` and `mplv_choice_material`. Crucially it gates on **BigQuery findability** — a sample SKU that isn't findable/sellable is suppressed from the cache so we never render an unbuyable swatch. Storefront then reads through the subgraph query `sampleAndSwatchProductsByMplv`, federation-composed with product/pricing. That serving path was Darpana's and Pranay's; my read work was the *management* grid (`getMaterialList`), which is a different consumer with different freshness needs — admins can tolerate a live SQL read, customers can't.

**Q: What's "findability" and why filter on it at serve time if you already validated at create time?**
> Findability = whether a SKU is actually sellable/visible right now (active, in a purchasable state). It's filtered at serve time because a sample's sellability changes *after* creation — it can go inactive, out of stock, or admin-only. Create-time validation can't predict that. So `SampleFindabilityService` drops non-findable **SUCCESSFUL** samples from responses, while **PENDING** samples are always shown (they're mid-creation). It's a freshness/consistency boundary: the catalog says "this sample exists," findability says "…and you can buy it today."

**Q: Material sample vs non-material sample — why does your system care?**
> A **material sample (1:many)** is backed by a catalog Material shared across many options — one fabric material, many sofa options, one reused swatch. A **non-material sample (1:1)** is standalone with no Material. They live in different tables and join differently: material samples via `tbljoinMaterialSampleProduct`; non-material via `tbljoinMPLVSampleOptionMapping` → `tblSampleProductOptionParentProductOptionMapping`. A real parity bug came from this: an **INNER JOIN** to the material-sample table dropped materials that had *no* linked sample yet, so the PDP lost the material-details card for that option — fixed by switching to a **LEFT JOIN** (that was Darpana's fix, PR #247, and it's a great example of a subtle join-semantics parity gap).

**Q: You said writes are bulk. How does a 10K-row create behave on partial failure?**
> Each item is processed **independently**: envelope-level problems (empty batch, over the size cap, malformed JSON) fail the whole request as HTTP 400; but a *valid* envelope returns 201/200 and you inspect `results[i].status` per item. Domain failures surface as **per-item `CMS` codes** — e.g. `CMS004` duplicate name, `CMS050` material vanished mid-flight, `CMS056` sample already notified, `CMS057` can't edit a Wayfair-library material, `CMS060–CMS068` sample schema-tag/base-cost validation. That controller/error-catalog framing was largely Shivam's; my create/update internals plug into it. The point is bulk operations need **row-level** outcomes, not a single pass/fail.

**Q: Where does Universal Change Tracking (UCT) fit, and why does it matter?**
> Every material/sample write emits a UCT event with a structured reason code, which builds the **supplier-facing audit trail** — that's literally KR2 (13 change types surfaced). It matters for trust and support: when a supplier asks "why did my material change," there's a logged, attributable answer instead of a support escalation. Pranay hardened the `MaterialSampleTrigger` UCT payload; the write services all publish through `MaterialChangeTrackingPublisher`.

**Q: The legacy tool sometimes failed to create sample SKUs silently (the "toggle orderable off/on" workaround). Why does your design fix that class of bug?**
> The legacy failure was *invisible*: a PHP side-effect that silently didn't fire, with no alert (the `#sample-skugen-errors` channel wasn't catching 1:many failures). We replaced it with an **explicit, durable, keyed Kafka event** plus tagged success/failure logging on publish. So "it didn't generate" becomes a *visible, ordered, replayable* event you can trace and re-emit — not a mystery a supplier fixes by toggling a checkbox. That's the difference between a silent side-effect and an observable pipeline.

### Curveballs
**Q: If you started over, what would you do differently?**
> Lead with the **outbox pattern** from day one instead of fire-and-forget + logging — it's the same producer code plus a table and a relay, and it removes the one genuinely lossy edge in the design. I'd also invest earlier in a **contract test** between my subgraph and the PMP/Storefront consumers so schema deviations (the ones Bugbot flagged: nullable-vs-empty-list, sampleId type mismatch) get caught in CI rather than review.

**Q: Where's the riskiest part of your design today?**
> The post-commit side-effects (MCR + Kafka) are best-effort by design. They're recoverable, but they're the parts that can silently under-deliver. That's why the monitoring tripwire and the outbox roadmap item both point there. I'd rather be explicit that "best-effort + observable + replayable" was a *choice* than pretend it's exactly-once.

**Q: Your service returns `CMS`-prefixed error codes. Why not just HTTP status codes?**
> Bulk semantics. A 10K-row `PUT` isn't one success/failure — it's per-item outcomes. HTTP status describes the request envelope; the `CMS0xx` codes describe **per-item** results (`CMS004` duplicate, `CMS050` not-found/rollback, `CMS500` item build failure) so the orchestrator can partially succeed and give the supplier row-level errors. That's the difference between "the request failed" and "rows 3, 47, and 900 failed for these specific reasons."

---

## 11. One-page cheat sheet (glance before the call)

- **My scope:** `catalog-material-service` (V2 REST write) + `catalog-material-subgraph-api` (GraphQL read) + sample-SKU Kafka producer + `tblplMaterialType` DB change.
- **Team map (say "I owned X; teammate owned Y"):** *Me* = V2 create/update parity + `getMaterialList` + sample-SKU producer. *Shivam* = bulk controllers + DB migration + error catalog. *Pranay* = read/serving subgraph + sample validation + findability + Storefront `sampleAndSwatchProductsByMplv`. *Darpana* = RFC + Aerospike warming job + material↔sample association consumer + MPL/MPLV compat.
- **End-to-end (draw §3.6):** orderable toggle → my Kafka event → compiler mints Sample SKU → Darpana's consumer writes link → Darpana's job warms Aerospike (BigQuery findability gate) → Pranay's Storefront query serves the PDP swatch.
- **Two concepts they'll probe:** material (1:many) vs non-material (1:1) sample; MPL/MPLV + CDF 2.0 write-cutover.
- **Business:** orderable samples = **~10x CVR, ~$26M/yr, $772 return AOV**; digital swatches **~8 bps CVR**. KRs: 18 workflows→CDF2, 13 audit change-types, **−25% support tickets**.
- **6 decisions:** (1) orchestration in PMP not a backend saga; (2) metadata **double-write** for parity; (3) sample trigger = **async, keyed, fire-and-forget, config-gated** Kafka; (4) **separate `MaterialItem`** read type (not the federation entity); (5) **cursor pagination**, resolve-ids-then-hydrate; (6) **view-scoped authz** (SUPPLIER/ADMIN) in the data layer.
- **Parity bugs I fixed:** audit timestamp lock-step; null-IRE guard; concurrent-delete → `CMS050` rollback; supplier-scope leak in sample filters; trigger-status hiding available samples; DB backfill edge case.
- **The issue:** fragile PHP write path + silent sample-gen trigger ("toggle orderable off/on" workaround). **The fix:** transactional Java parity + durable observable Kafka event + reference data + read grids.
- **Best story:** silent-drift bug class → thought in failure modes, used Bugbot but verified with BigQuery, per-item vs per-batch blast radius.
- **Roadmap answer to "what next":** transactional **outbox** + consumer contract tests.
- **Key IDs:** Epic `CPG-1560` / parent `MTS-2226`; my tickets `CPG-1864` (create), `CPG-1865` (update), `CPG-1893` (list), `CPG-1894` (classes), `CPG-1235` (read use-cases), `PLATSOPS-3781` (DB). Kafka topic `samples_sku_creation_general`. Tokens: 2001 name, 2002 class, 2003 mfr id, 2004 mfr part #, 9006 supplier name.

---

## 12. Evidence & source index (to defend any claim)

**My Jira (Product Grouping):**
- [CPG-1864 — V2 create material parity (metadata Mm*, DsID, supplier link, MCR, sample-SKU Kafka)](https://projecthub.service.csnzoo.com/browse/CPG-1864)
- [CPG-1865 — V2 update material parity (Mm* projection, MfDsID audit, CMS050, sample-SKU on update)](https://projecthub.service.csnzoo.com/browse/CPG-1865)
- [CPG-1893 — Get Material List](https://projecthub.service.csnzoo.com/browse/CPG-1893)
- [CPG-1894 — Get Material Class](https://projecthub.service.csnzoo.com/browse/CPG-1894)
- [CPG-1235 — Identify READ use cases for Samples/Swatches/Materials](https://projecthub.service.csnzoo.com/browse/CPG-1235)
- [PLATSOPS-3781 — Add sample class name in tblplMaterialType](https://projecthub.service.csnzoo.com/browse/PLATSOPS-3781)

**My GitHub PRs:**
- [catalog-material-service #189 — V2 create/update: Mm* projection, DsID/MCR JDBC, sample-SKU Kafka, CMS050](https://github.com/wayfair-shared/catalog-material-service/pull/189)
- [catalog-material-subgraph-api #75 — material-list GraphQL schema](https://github.com/wayfair-shared/catalog-material-subgraph-api/pull/75)
- [catalog-material-subgraph-api #79 — getMaterialList resolver impl](https://github.com/wayfair-shared/catalog-material-subgraph-api/pull/79)
- [wayfair-secure/db #33417 — tblplMaterialType sample-class column + backfill](https://github.com/wayfair-secure/db/pull/33417)
- [SampleSkuCreationProducer / Properties / Publisher (catalog-material-service streaming)](https://github.com/wayfair-shared/catalog-material-service/blob/main/material-service-streaming/src/main/java/com/wayfair/catalog/material/service/streaming/producer/SampleSkuCreationProducer.java)
- [material-list.graphqls (schema)](https://github.com/wayfair-shared/catalog-material-subgraph-api/blob/main/src/main/resources/schema/material-list.graphqls)

**Teammates' work (so you can speak to the whole system — cite honestly as theirs):**
- **Shivam Garg** — V2 bulk write controllers + DB migration backbone: [MaterialControllerV2](https://github.com/wayfair-shared/catalog-material-service/blob/main/material-service-app/src/main/java/com/wayfair/catalog/material/service/controller/v2/MaterialControllerV2.java) · [SamplesControllerV2](https://github.com/wayfair-shared/catalog-material-service/blob/main/material-service-app/src/main/java/com/wayfair/catalog/material/service/controller/v2/SamplesControllerV2.java) · [Bulk Notify Sample Available CPG-1815](https://projecthub.service.csnzoo.com/browse/CPG-1815) · [DB migration CPG-1957](https://projecthub.service.csnzoo.com/browse/CPG-1957) / [consolidation jobs CPG-1958](https://projecthub.service.csnzoo.com/browse/CPG-1958) · [swatch-orderable BigQuery CPG-1666](https://projecthub.service.csnzoo.com/browse/CPG-1666)
- **Pranay Venkat Battu** — read/serving subgraph + sample validation + findability: [material-by-sample-id CPG-1901](https://projecthub.service.csnzoo.com/browse/CPG-1901) · [sample findability PR #80](https://github.com/wayfair-shared/catalog-material-subgraph-api/pull/80) · [market-context PR #83](https://github.com/wayfair-shared/catalog-material-subgraph-api/pull/83) · [non-material samples serving PR #101](https://github.com/wayfair-shared/catalog-material-subgraph-api/pull/101) · [sample-create validation V2 PR #290](https://github.com/wayfair-shared/catalog-material-service/pull/290) · [CDF-compat subgraphs CPG-1959](https://projecthub.service.csnzoo.com/browse/CPG-1959)
- **Darpana Sinha** — system RFC + async serving/warming + association pipeline: [Materials RFC](https://docs.google.com/document/d/1COewEFb5M_K4IagAQVHPIehreImN_x5Y96zslpD4yIw) · [Future Scope Discussion](https://docs.google.com/document/d/1sE8LAvB4w4FCZz_Yj5qcIYHi1dWu3ei14CBwc2UV_MA) · [PG Samples & Materials Tracker](https://docs.google.com/spreadsheets/d/1ea35WGodHYNcTHqcy7RWf8n0P62g5KjCvJn0XLOgh90) · [Aerospike warming PR #212](https://github.com/wayfair-shared/catalog-material-service/pull/212) · [materialless-sample LEFT JOIN fix PR #247](https://github.com/wayfair-shared/catalog-material-service/pull/247) · [MPL/MPLV compat CPG-1845](https://projecthub.service.csnzoo.com/browse/CPG-1845) · [SF Material Subgraph discovery CPG-1983](https://projecthub.service.csnzoo.com/browse/CPG-1983)
- **Serving bugs worth knowing (Darpana):** [Samples not in PMP after 24h — CPG-2000 (Critical)](https://projecthub.service.csnzoo.com/browse/CPG-2000) · [Unsupported sample class 7376 markable orderable — CPG-2007](https://projecthub.service.csnzoo.com/browse/CPG-2007)

**Program / architecture / product:**
- [Epic CPG-1560 — Samples Platform: Materials & Orderable Samples Rebuild](https://projecthub.service.csnzoo.com/browse/CPG-1560)
- [Parent MTS-2226 — (Primary) Materials and Samples: CDF2/Modernize Workflow Migration (KR1/2/3)](https://projecthub.service.csnzoo.com/browse/MTS-2226)
- [ADR — Materials and Samples (PMP orchestration flow, sequence diagram)](https://docs.google.com/document/d/1w2WBBD5ozn7OuSgxMxLv5CT5GBwKfdYHKUO-o-3l-2w)
- [Summarized PRD — Materials & Samples Platform (Phase 1)](https://docs.google.com/document/d/1LF03Qf2i8Nu6zzsHYOJKzqV0fmmj9vA_9gMOr66VZGA)
- [Materials and Samples Discovery (deck: problems/objectives/material types)](https://docs.google.com/presentation/d/1ZhGRW1CIh9k1FrHh4oieaVuOD4dD3ECHgUaDG0I_Bug)
- [W27 Product Grouping Roadmap (business-impact numbers: 10x CVR, $26M, 8 bps, $772 AOV)](https://docs.google.com/document/d/1kh35QCHW0eEaFc0HkQRrBesETa4J5OmKy7rVej-Xrqo)
- [Material & Samples — Confluence feature page (feature flags, dev/EM/PM)](https://wayfaircorp.atlassian.net/wiki/spaces/SDIY/pages/1803129706)
- [Merch Tools — Materials & Samples Test Plan (QE scope)](https://wayfaircorp.atlassian.net/wiki/spaces/GSTQE/pages/2148237988)
- [Catalog Material Subgraph Contract (my API contract doc)](https://docs.google.com/document/d/1iufYvYRDgkUDRmJHff95l_ZeJMSw2848P6LC6K-NSqQ)
- [Product Grouping CDF 2.0 (my doc: PG ownership of material data/association/orchestration)](https://docs.google.com/document/d/1J_-bXs9tQCLxM2diyewpDXgBSRRJCf4Ff3kXXWUylHE)
- [CDF 2.0 sample/swatch/materials — API inventory (my doc)](https://docs.google.com/document/d/1JkCiQVNbLlvMbricS_GJdNUB_ptDdkQFJPEmOtjM2vY)

---

### Final reminder before you walk in
You are the person who took a **fragile, silent, PHP-era catalog write path** and turned it into a **transactional, observable, parity-guaranteed platform** — and you did it by reasoning about **failure modes, blast radius, and cross-team contracts**, not by shipping features. Lead every answer with a **decision and its tradeoff**, quantify with the **$26M / 10x / −25%** anchors, and when grilled, reach for the **outbox** and **contract-test** roadmap answers to show you already see past the current design. Good luck.
