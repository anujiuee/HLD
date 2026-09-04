# Senior SDE 3 (Backend) — Related Items / Cross-Class Engine Deep Dive

**Presenter:** Anuj Arora   **Partner:** Siddhant Panda
**Audience:** Hiring manager + Bar Raiser, senior backend (SDE 3 / FAANG-equivalent)
**Format:** ~30–35 min narrated project + hard technical Q&A
**Grounding:** Internal Glean docs, Jira (CPG-*), GitHub, this repo. Researched 4 Sep 2026.

This is a spoken run-sheet **plus** a backend deep-dive. Story spine is Section 1–8; the engineering depth a senior interviewer will push on lives in Sections 9–14. Lead with narrative, but be ready to drop into any deep-dive box on demand.

---

## Honesty guardrails (read once)

- **Doc-backed, quote freely:** FULL `never/~48h → ~9–12h`; LEGAL/USER_INPUT `~15–20 min`; Kafka `8→20` partitions (~2.5×); memory `120–130 GB → <25 GB`; heavy SQL step `~5 min → ~1–2 min`; retry waste `~-30%`; on-call debug `4–6h → 1–2 min`; ~5306 FULL mappings; heaviest mapping ~1.9M rows / ~25 min; ~10% mappings failed `varchar→numeric`; Nov-2023 sample 48/30/21/1%; Compatible ~$11.5M GRS YTD.
- **Deck/product framing — say "approximately, from our product decks":** "**−92%, 2 days → 2 hours, 85% in window**", ~70% PDP reach, CVR/ATC lifts, BTB ~$18.9M.
- **Never** claim Phase 3 (priority topics, async global writes, retry/DLQ) shipped.
- **Never** claim Siddhant's CPS V2 priority PR or PHP globalization as solely yours.
- Forgot a number? **Point at the doc — don't invent.**

---

## Timebox (≈33 min + buffer)

| # | Section | Min | Goal |
|---|---|---|---|
| 1 | Introduction | 3 | System + headline |
| 2 | Problem | 3 | Broken + unpredictable |
| 3 | Business context | 3 | Legal/safety + revenue + scale |
| 4 | Technical challenges | 7 | Three root causes, deep |
| 5 | Improvements (mine) | 7 | Phased, ticketed, backend detail |
| 6 | Issues | 3 | Concrete bugs |
| 7 | How we solved it | 4 | Forced lever order + results |
| 8 | Business impact | 3 | Operational + revenue protection |
| — | Buffer | 2 | — |

**5-minute cut:** (1) Related Items = merch-curated complementary SKUs, Cross-Class rules expand to millions of SKU↔SKU edges served on PDP via CPS. (2) The FULL expansion job never finished, starving legally-required work behind it — root cause was a shared Kafka consumer group whose per-message processing exceeded `max.poll.interval.ms`, plus multi-minute SQL over millions of rows. (3) We sequenced visibility → memory → Kafka parallelism → SQL → priority, landing critical rules in ~2h (FULL ~9–12h).

---

## 1. Introduction (3 min)

> **Say this:** "I'm a backend engineer on Catalog Product Grouping. I own the Related Items / Cross-Class engine with Siddhant Panda. Merchandisers curate 'buy this with that' rules — a sofa class maps to an ottoman class, or an anti-tip kit is legally required with a dresser. My service **expands those class-level rules into millions of concrete SKU-to-SKU edges** and persists them to SQL Server, materializes them into Aerospike/Compatible caches, and serves them through the Compatible Product Service to every PDP cross-sell carousel. The system is an **event-driven, Kafka-orchestrated batch pipeline** on Java/Spring Boot/K8s. When I inherited the incident, the full expansion effectively **never completed** — 48 hours or never — and legally-required rules were starved behind it. I turned that into a critical-path SLA of ~2 hours."

Two write paths — state both:

| Type | Semantics | Weight |
|---|---|---|
| **Cross-Class** | Class↔Class / Class↔SKU rule + filters/conditions → **expands into millions of SKU↔SKU rows**. | Heavy path (fixed) |
| **SKU–SKU** | Explicit anchor→target lists via Quick Loader. | Parallel, lighter, Aerospike-served |

Priority tiers (drives the later job-type split): **Legally Required / Required Component → Necessary For Use → Functionally Helpful → Stylistically Helpful.**

> **Why it's a senior-backend project:** distributed orchestration (Kafka consumer groups, partitions, delivery semantics), a hostile OLTP write pattern (millions of rows per unit of work on a shared SQL Server), JVM memory under load, cache coherence, and a **forced remediation sequence** under a live compliance risk.

---

## 2. Problem explanation (3 min)

> **Say this:** "Merch changes in the Cross Class Tool weren't landing — weeks, a month, or never. We sampled November: of 345 changes, **48% correct, 30% completely missing, 21% mixed active/inactive state**. Legal rules were being pushed manually by Catalog Identifiers as a stop-gap. The structural sin: **a single FULL backfill shared one Kafka consumer group and one SQL write path with legal and user-input work**, so a big backfill starved the safety-critical stuff."

| Symptom | Detail |
|---|---|
| FULL never finishes | Batch-topic lag climbs monotonically; ~48h+ or never |
| Critical jobs starved | LEGAL + USER_INPUT stuck behind FULL in the same group |
| Merch pain | Only ~48% of sampled changes fully processed |
| Legal risk | Missing anti-tip / drain-hose relationships → manual CID pushes |
| Worker health | Heap pinned; cluster 120–130 GB spikes; crash loops |
| SQL | ~5 min/mapping resolve; million-row upsert timeouts; `varchar→numeric` on ~10% |
| Consumer < producer | `max.poll.records=20`, 8 partitions → permanent lag |

---

## 3. Business context (3 min)

> **Say this:** "Reach isn't 'N registered users' — it's the majority of PDP traffic where Compatible / Related Items / Buy-Together render. Stale rules mean customers miss **required parts** and we **leak attachment revenue**."

| Signal | Value | Confidence |
|---|---|---|
| Compatible GRS | **~$11.5M YTD** | Doc-backed |
| Reach | ~70% PDP visitors on a Compatible surface | Deck — soften |
| Cross-sell lift | +0.5% CVR, +0.48% ATC | Deck |
| Placement | +0.80% VCD/visitor, +0.55% Rev/visitor | Deck |
| Downstream | BTB ~$18.9M annual incremental GRS on this data | Deck |

**Safety anchor (your Highest-Standards line):** "A stale legal rule means a dresser can surface with **no anti-tip kit** — a safety/compliance exposure, not a missed upsell. That's why I refused to let legal rules queue behind a two-day backfill."

**Scale:** ~5,306 Cross-Class mappings (FULL); heaviest ~1.9M rows; ~24 legal mappings every 4h; USER_INPUT ~1–2/hour; SKU–SKU ~6–8M messages/partition, 9 of ~14 brand catalogs. Rule mix: legal 0.4%, required 2%, necessary 16%, functionally helpful 51%, stylistically helpful 31%.

---

## 4. Technical challenges (7 min) — the three root causes, deep

> **Say this:** "There wasn't one bug. Three independent root causes stacked in one pipeline, and each masked the next."

### 4.0 The pipeline (draw it)

```
Merch tools (CCT / Quick Loader / Related Items Admin)
  → Jenkins: FULL | LEGALLY_REQUIRED | USER_INPUT   (command param)
  → API → Kafka JOB topic   (UpXSellCreateRelatedItemsMessageQueue)
  → SimpleKafkaMessageConsumer: expand command → 1 msg per mapping (+ tblCrossClassRulesQueue status)
  → Kafka BATCH topic       (UpXSellCreateRelatedItemsBatchMessageQueue)   ← SINGLE consumer group, all 3 job types
  → BatchKafkaMessageConsumer → RelatedItemsCreationService (per mapping, 7 steps):
        1 upsert tblRelatedClass                         <1s
        2 load anchor rule from mapping                  <1s
        3 load conditions/filters (7–8 table join)       <1s
        4 RESOLVE related SKUs from filters              ~5 min  (10% varchar→numeric fail)
        5 upsert tblRelatedItem (local, ~1.3M rows)      ~5 min  (single-statement timeout)
        6 upsert tblGblRelatedClass (8–10 rows)          <1s
        7 upsert tblGblRelatedItem (~1.9M rows)          ~15 min (800 × 2500-row batches)
  → Mapping / Related-Product / Anchor caches (Aerospike)
  → CPS GraphQL/REST → SMART Recs / PDP carousels (Related Items = RS3)
```

Mapping **6097** (picture frames) is the canonical example: **~25 min, ~1.9M global writes**. Steps 1–3 and 6 are sub-second; **steps 4, 5, 7 are the entire job**. That single observation reframed "Kafka is lagging" into "SQL write amplification is the disease; Kafka lag is the symptom."

### 4.1 Root cause 1 — Kafka consumer-group rebalancing (distributed-systems depth)

**The trap:** the batch topic had **8 partitions / 8 consumers in one group**, `max.poll.records=20`, `max.poll.interval.ms=30 min`.

Kafka's cooperative model: after each `poll()`, a consumer must call `poll()` again within `max.poll.interval.ms` or the **group coordinator considers it dead** and triggers a **rebalance**, reassigning its partitions. A single heavy mapping took **>30 min** in `RelatedItemsCreationService`, so the poll loop blew the interval. When the consumer finally tried to commit, it got:

```
org.apache.kafka.clients.consumer.CommitFailedException:
Commit cannot be completed since the group has already rebalanced and
assigned the partitions to another member... the time between subsequent
calls to poll() was longer than the configured max.poll.interval.ms...
```

Cascade:
1. Consumer exceeds interval → coordinator evicts it → **rebalance**.
2. Partition reassigned to another consumer that **also** chokes on heavy mappings → rolling detach.
3. **All consumers eventually detach** → "updated mapping count" drops to **0** (no consumers on the topic).
4. Batch-topic **retention is 3 days** → undelivered messages **expire** → those mappings **silently never refresh** (this is the 30% "missing" in the sample).
5. Producer keeps re-enqueuing `pending` mappings hourly (USER_INPUT), so when consumers briefly reattach they **reprocess duplicates** — wasted CPU/SQL.

**Heartbeat vs poll interval nuance (be ready):** `heartbeat.interval.ms`/`session.timeout.ms` keep liveness on a background thread, but **`max.poll.interval.ms` governs progress of the processing thread**. Heartbeats were fine; *processing* wasn't. That's why "just raise session timeout" is the wrong fix.

**Partition-sizing math you actually did:** producer ~5500 msgs/48h × ~0.5 KB ≈ 2.5 MB/48h. Consumer throughput at ~15 min/msg ≈ 0.5 KB / 900 s. Required partitions ≈ producer-rate / consumer-rate ⇒ **~30**. We shipped **20** as a proportionate step (DB connections were the next ceiling), not the theoretical 30.

### 4.2 Root cause 2 — SQL write amplification on a shared OLTP (data-layer depth)

The unit of work wrote **millions of rows against a shared SQL Server** other services depend on.

**Step 4 — resolve related SKUs (~5 min).** A CTE (`SourceProduct`) joins `tblCrossClassRule → tblCrossClassRuleMapping → tblJoinProductClass → tblProduct → tblGblProduct → tblCrossClassRuleTarget → tblCrossClassRuleProduct → tblProduct`, with `ROW_NUMBER() OVER (PARTITION BY anchor,target ORDER BY isActive)` for dedup. Then it **self-joins `tblProductTag` five times** (`productTag8901…8905`) and applies, per tag, `ISNUMERIC(...)` + `CAST(... AS DECIMAL(18,4))` on values first cleaned with nested `REPLACE(...CHAR(9/10/13))`. Two failure classes:
- **Plan blow-up:** repeated joins on the same table + per-row string→decimal casts wreck the query plan.
- **`varchar→numeric` crash on ~10% of mappings:** tag values like `"2 metres"` / `"2 m"` can't cast, throwing `Error converting data type varchar to numeric`, aborting the whole mapping.

**Step 5 — local `tblRelatedItem` (~5 min).** One statement upserting **~1.3M rows** → lock duration + timeout risk.

**Step 7 — global `tblGblRelatedItem` (~15 min).** ~1.9M rows in batches of **2500** ⇒ ~800 iterations × ~1 s. Global tables are read through table-valued functions (`fnGblRelatedItem(1)`, `fnGblClass`, `fnGblProduct`) — an extra abstraction layer over global brand-catalog data.

**`WITH (NOLOCK)` everywhere:** read-uncommitted, chosen for throughput on a shared DB — accepted dirty reads during concurrent merch edits. Defensible for FULL, arguably wrong for LEGAL.

### 4.3 Root cause 3 — JVM memory + connection pool + blind observability (runtime depth)

- **Hikari `maximumPoolSize=10`** while attempting millions of parallel-ish queries → threads block on connection acquisition; effective serialization.
- **8 pods pinned >7.5/8 GB**; a **leak** drove cluster memory to **120–130 GB** and pods into **OOM crash loops** — and a crash mid-mapping means an incomplete unit that gets retried (amplifying everything above).
- **Observability blind spot:** for FULL/LEGAL we wrote a **single** `tblCrossClassRulesQueue` row marked *completed before* batch processing, so per-mapping latency was unmeasurable except for USER_INPUT. **You cannot optimize what you cannot time.**

---

## 5. Improvements — what I drove (7 min)

> **Say this:** "The order was **forced by the system**: you can't fix what you can't see, so **visibility first**; then **stop the OOM** so a unit survives; then **parallelize** with Kafka; then **fix the SQL** that parallelism now exposes; then **prioritize**. Dataflow is the re-platform *after* the bleeding stops."

**Lever order:** See it → don't OOM → parallelize → fix SQL → prioritize → (later) Dataflow.

### Phase 1 — visibility + infra (May 2024)

| Action | Ticket | Backend detail | Result |
|---|---|---|---|
| Per-mapping metrics + queue rows | CPG-136 | Emit Datadog/Grafana timers per mapping; write a `tblCrossClassRulesQueue` row **per** mapping for FULL/LEGAL, not one for the batch | Debug **4–6h → 1–2 min**; every later win measurable |
| `IN_QUEUE` status | CPG-169 | New non-terminal state so the producer **won't re-enqueue** a mapping already sitting in Kafka; breaks the duplicate-reprocess loop | **~-30%** retry waste (~1000 mappings; ~16h saved) |
| Memory + Hikari 10→20 | CPG-149 | Raise heap headroom + pool so a whole mapping finishes inside one pod; consumers stop detaching | Crash loops fixed; LEGAL processable |
| Memory leak fix | CPG-219 | Release retained references after use (heap analysis) | **120–130 GB → <25 GB**, stable |
| Kafka 8→20 partitions/consumers + poll timing | CPG-179 | Match consumer parallelism to producer; keep consumers ≥ producer; tune poll cadence | **~2.5×**; 48h-never → **~18h** |
| Queue-status correctness | GitHub #474 | Fix pending/in-progress/completed transitions (co-authored Siddhant) | Consistent state machine |

**Phase-1 outcome: FULL ~12h; LEGAL + USER_INPUT ~15–20 min.**

### Phase 2 — code / SQL (Jun 2024)

| Action | Ticket | Backend detail | Result |
|---|---|---|---|
| Query rewrite + typecast fix | CPG-172 (8 SP) | Collapse the repeated `tblProductTag` self-joins; **move the filter/predicate step out of SQL into app memory** (type-safe parse instead of SQL `CAST`); fix `varchar→numeric` | **~5 min → ~1–2 min**; **~-3h** on FULL; ~10% dead mappings refresh |
| Write batching / timeout fixes | CPG-173 | Local `tblRelatedItem` upserts in ~1000-row batches; global batch **2500 → ~1000–1500** to stay under timeout/lock windows | Fewer SQL timeouts / silent failures |

**Phase-2 outcome: FULL ~9h.**

### Phase 3 — designed, not shipped (say clearly)

- **Priority topics:** separate Kafka topics per command so FULL can never starve LEGAL/USER_INPUT.
- **Async global writes (CPG-187):** move steps 6–7 to their own topic/consumer so local write latency isn't coupled to the ~15-min global write.
- **Retry/DLQ:** replace ack-on-exception with bounded retries → dead-letter queue.
- Then CPS/Related-Item-Worker **reimagined** + **Dataflow (Beam)** shadow, and the **CDF/GBQ read-path** migration (BigQuery reads under feature flags with MSSQL fallback + parity logging).

**Own your slice:**
> "I drove the RCA, metrics, the SQL rewrite, Kafka/Hikari/memory tuning, the `IN_QUEUE` state, and later the architecture + CDF/GBQ read path. Siddhant owned the memory-leak ticket, worker/tool ownership, CCT globalization, and the operational KT/playbooks for cache and serving semantics. We paired on the leak and the queue-status state machine."

---

## 6. Issues — concrete bugs & incidents (3 min)

| Issue | Root | Where |
|---|---|---|
| `CommitFailedException` | processing > `max.poll.interval.ms` → rebalance → detach | Cross-Class Issues |
| Message expiry | 3-day retention + detached consumers → mappings never refresh | Cross-Class Issues |
| `varchar→numeric` | SQL cast on tag values with units → ~10% mappings abort | CPG-172 |
| Million-row timeouts | single-statement upserts of 1.3M/1.9M rows | CPG-173 |
| Leak / crash loops | retained refs → 120–130 GB → OOM | CPG-219 |
| SKU–SKU crash loops | 2×2 GB pods for 7–8M records; **no Hikari (new connection per query)**; `allowRecsService` flag + index-out-of-bounds fix; CA/UK/US each >2h | SKU–SKU doc |
| Globalization gaps | local `tblRelatedItem` w/o correct `tblGblRelatedItem`; global Jenkins job timed out → admin-tool workaround (Siddhant) | Siddhant KT |
| Deactivated rule still on PDP | cache/global not purged after deactivation | CPG-1180 |

---

## 7. How we solved it (4 min)

> **Say this:** "Each lever had a real alternative I rejected."

- **See it** (CPG-136): per-mapping timers made 4–6h debugging into 1–2 min and made everything after it measurable.
- **Don't OOM** (CPG-149/219): leak fix **and** headroom — scaling alone masks the leak until a real 5k FULL; the leak fix alone still OOMs without headroom.
- **Parallelize** (CPG-179): 8→20 with matching consumers, ~2.5×, never→~18h. Not 50 — MSSQL connections and rebalance cost dominate past ~20.
- **Fix SQL** (CPG-172/173): consolidate joins, filter in-memory (type-safe), batch ~1000 rows. Surgical — keep pushdown for the joins the DB does well.
- **Prioritize:** job-type commands now (USER_INPUT/LEGAL on their own cadence to 15–20 min); priority **topics** deferred to Phase 3.

> **Headline (softened correctly):** "Critical rule-update latency down ~**92% — roughly two days to two hours, ~85% of rules in window**. Precisely: that's the **merch-visible / critical-path SLA**, not 'every FULL mapping in two hours' — FULL itself is ~9–12h."

---

## 8. Business impact (3 min)

| Metric | Before | After |
|---|---|---|
| Critical rule freshness | ~48h / never | ~2h (~85% in window) |
| FULL job | never / 48h+ | ~9–12h |
| LEGAL / USER_INPUT | starved | 15–20 min |
| Worker memory | 120–130 GB | <25 GB |
| Kafka partitions | 8 | 20 (~2.5×) |
| SQL get-related | ~5 min | ~1–2 min |
| Retry waste | high | ~-30% |
| On-call debug | 4–6h | 1–2 min |

> **Honesty guard (say it):** "The win is documented as **operational** — merch QA velocity + legal freshness. There's no A/B claiming +X% GRS from the latency alone. I tie it to **protecting the ~$11.5M Compatible stream and unblocking BTB/cross-sell experiments** — not to inventing a revenue delta."

---

## 9. Deep dive: Kafka & delivery semantics

**Consumer group / rebalance.** One group, 8 partitions, 8 consumers. `max.poll.interval.ms` bounds the **processing thread**, not the heartbeat thread. Long mappings → interval breach → rebalance → `CommitFailedException` → rolling detach → 3-day expiry → data loss.

**Fixes and why.**
- Raise partitions 8→20 (+ consumers) → more parallel units, smaller queue depth per consumer.
- `IN_QUEUE` status → producer idempotency guard against re-enqueue → cuts duplicate reprocessing.
- Deferred: **priority topics** (isolation) and **retry/DLQ** (bounded retries instead of ack-on-exception).

**Delivery semantics.** **At-least-once + upsert idempotent writes.** No exactly-once (EOS). Acceptable because re-processing a mapping is an upsert; the real defect was **lost** messages (expiry), not duplicates.

**Likely follow-ups:**
- *Ordering?* Per-partition ordering only; mappings are independent, so we don't need global order — but the **partition key should be mapping ID** for stickiness and to avoid two consumers touching the same mapping.
- *Backpressure?* Consumer lag is the signal; we reduced per-message cost (SQL) rather than just adding consumers, because consumers ≫ DB capacity just moves the bottleneck to SQL.
- *Poison messages?* Today ack-on-exception drops them; Phase-3 DLQ with retry budget is the correct design.

---

## 10. Deep dive: SQL & the data layer

**Schema (name these):** merch side `tblCrossClassRule`, `tblCrossClassRuleMapping`, `tblCrossClassRuleTarget`, `tblCrossClassRuleProduct`, `tblCrossClassRulesQueue`; product side `tblProduct`, `tblJoinProductClass`, `tblProductTag`; relationship output `tblRelatedClass`/`tblRelatedItem` and globals `tblGblRelatedClass`/`tblGblRelatedItem` via TVFs `fnGblRelatedItem/Class/Product(1)`.

**Why step 4 was slow:** `ROW_NUMBER()` dedup over a wide join, **five self-joins on `tblProductTag`**, and per-row `ISNUMERIC`+`CAST(... DECIMAL(18,4))` over `REPLACE`-cleaned strings. Casting strings to decimals inside the predicate is non-SARGable and plan-hostile; unit-bearing values (`"2 metres"`) throw.

**The fix, stated as an engineering principle:** *push down what the database is good at (set-based joins), pull up what it's bad at (row-wise string parsing / conditional filtering).* We consolidated similar joins and moved the filter evaluation into typed Java, which also made `varchar→numeric` a **parse-and-skip** rather than a **whole-mapping abort**.

**Write path:** replace single mega-`INSERT/UPDATE` (lock time, timeout) with **bounded batches** (~1000 local; 1000–1500 global). Tradeoff accepted: batch checkpoint/retry bookkeeping for timeout safety.

**Connection pool:** Hikari 10 was the hidden serializer; raised to 20 **in proportion to** partitions — you can't scale partitions without scaling the pool, or you just relocate the wait.

**Consistency:** `NOLOCK` = read-uncommitted (throughput over dirty-read safety on a shared DB). Local then global writes ⇒ **geo lag coupled to US compute** until Phase-3 async global.

---

## 11. Deep dive: JVM memory & runtime

- **Symptom:** 8 pods >7.5/8 GB, cluster 120–130 GB spikes, OOM crash loops during FULL.
- **Diagnosis:** retained references accumulating across the per-mapping loop (large result sets held longer than needed).
- **Fix:** release objects after use + raise heap ceiling; result stable **<25 GB**. Both together — a leak fix without headroom still OOMs on a real 5k FULL; headroom without the leak fix just delays it.
- **SKU–SKU runtime:** HPA 2→8 pods, memory 2→4 GB, introduced Hikari (was opening a **connection per query**), fixed an index-out-of-bounds and the `allowRecsService` flag path. Open item you flagged: HPA-scaled pods' memory didn't drop → suspected unbounded in-heap accumulation.

---

## 12. Deep dive: serving path, caches & CPS

- Workers materialize SQL → **Aerospike**. SKU–SKU key = `brandCatalogId + anchorSKU`, value = ranked related products (`ROW_NUMBER() ... ORDER BY review count`), with `CacheExpiryTimeStamp = GETUTCDATE()+7` (7-day record TTL). `kit_count`/`OPENJSON` used to filter kits and target anchors.
- **CPS GraphQL/REST** reads caches and returns groups; Related Items surface as **RS3**. CPS V2 duplicate priority (Siddhant): **RS3 > RS1 merch-curated > RS4 automated-seed > RS2 DS**.
- **Cache correctness gotchas (senior bait):** Anchor cache vs Related-Products cache must not mix source types or RS metadata is wrong; Aerospike TTL is **record-level, not per-item**, so a stale SKU can live inside an otherwise-live key — argues for per-item expiry in a redesign.

---

## 13. Design-decision cards (have 3–4 cold)

**A · Keep Kafka** over FIFO/DB-poll (no partition parallelism, painful 5k fan-out) or Pub/Sub-only (weak ordered parallel consume). Tradeoff: rebalance care.
**B · Keep MSSQL as write SoR** — OLTP semantics CPS depends on; GBQ is for heavy **reads** under CDF, never SoR writes.
**C · Partitions 8→20, not 100** — invert consumer≪producer without drowning DB connections; raise pool/memory in proportion.
**D · Fix leak AND scale pod** — neither alone survives a real FULL.
**E · Batched SQL + filter in memory** — move only plan-hostile predicates; keep pushdown for good joins.
**F · Three job commands; priority topics deferred** — prove SLA first, re-plumb topics later.
**G · Dataflow (Beam) future**, not Spark (self-managed for batch-only) / Flink (streaming overkill with a big batch FULL). Shadow mode, Phase-N.
**H · Aerospike for SKU–SKU serving** — key = brandCatalog+anchor, rank by reviews; open item: 48h→daily refresh, per-item TTL.

---

## 14. Hard grilling bank (senior backend)

Answer as **situation → constraint → options → decision → metric → residual risk**.

**Why 20 partitions, not 50?** Consumers must catch producer without saturating MSSQL connections; 8→20 = 2.5×, never→~18h; beyond ~20 the bottleneck is DB, plus rebalance cost.

**Why not just raise `max.poll.interval.ms`?** It hides stuck consumers; you still hold partitions and lag grows. Only a temporary bridge while shrinking per-message cost (batch size, SQL).

**Heartbeat vs poll interval?** Heartbeat thread kept liveness; the **processing** thread breached `max.poll.interval.ms`. Raising `session.timeout.ms` wouldn't help.

**Exactly-once?** No EOS; at-least-once + idempotent upsert. Lost messages (expiry) were the defect, not duplicates.

**Idempotency / concurrency?** Upsert-safe; partition key should be mapping ID so the same mapping stays on one consumer; concurrent same-mapping writes are the residual risk to design out.

**Why filter in app, not SQL?** SQL `CAST`/`ISNUMERIC` on tag strings is non-SARGable, plan-hostile, and aborts on unit values; typed Java parsing is faster and turns a crash into a skip. Cost: heap (why memory was raised first).

**`NOLOCK` risks?** Dirty reads during merch edits; accepted for FULL throughput; LEGAL should use snapshot isolation if redone.

**Why batches of ~1000?** 2500 timed out; 1000–1500 stayed under lock/timeout windows; I'd re-tune from timeout + lock-wait metrics, not folklore.

**Consistency across geos?** Local then global couples geo freshness to US compute; async global (Phase-3) = eventual per BclgID; CPS cache = more eventual. Debug order: SQL → cache → GraphQL.

**Why keep MSSQL, not BigQuery?** OLTP SoR for CPS; SoR writes to GBQ break transactional serving. GBQ for read joins under CDF.

**Why fix the leak if you can scale?** Scaling masks it until a real 5k FULL; leak fix alone still OOMs without headroom.

**What's the SLO?** Operational LEGAL/USER_INPUT 15–20 min, FULL <1 day. No formal error-budget SLO — I'd add per-command freshness SLO, lag alert, expired-message counter.

**Why FULL every 48h?** Catch catalog drift (price/tags/active) CCT edits don't enqueue; cost is stamping LEGAL. Better: event-driven tag changes + small FULL (CDF/GBQ direction).

**How would you re-architect greenfield?** Priority topics per command; async local/global split; Dataflow for the terabyte joins with batched MSSQL sinks; per-item cache TTL; event-driven incremental instead of a 48h FULL; DLQ with retry budget.

**Conflict with Siddhant?** Multithread-vs-async-global was a genuine debate; we split RCA vs implementation, paired on the leak and the queue state machine.

**Biggest thing still broken?** FULL can still starve LEGAL until topics are split; Aerospike record-level TTL; 48h SKU–SKU cadence.

---

## 15. Numbers cheat sheet (with confidence)

| Claim | Value | Source |
|---|---|---|
| FULL mappings | ~5306 | Cross-Class Issues |
| Active rules / legal | ~5901 / 24 (0.4%) | Job Issue |
| Nov sample | 48/30/21/1% | Job Issue |
| Compatible GRS | ~$11.5M YTD | Job Issue |
| Mapping 6097 | 25 min, 1.9M rows | Cross-Class Issues |
| Steps 4/5/7 | ~5m / ~5m(1.3M) / ~15m(800×2500) | Cross-Class Issues |
| varchar fail | ~10% | Cross-Class Issues |
| Kafka before | 8 part/8 cons, poll 20/30min, 3-day retention, ~30 needed | Cross-Class Issues |
| Hikari / mem | pool 10; pods >7.5/8 GB | Cross-Class Issues |
| FULL after | ~12h → ~9h | Action Plan |
| Kafka after | 8→20 (~2.5×), 48h→18h | CPG-179 |
| Leak | 130 GB → <25 GB | CPG-219 |
| CPG-172 | 8 SP, 5→1–2 min, ~-3h FULL | Jira |
| SKU–SKU | 7–8M recs, 2×2GB, >2h CA/UK/US, TTL 7d | SKU–SKU doc |
| **-92% / 2d→2h / 85%** | headline | **Deck — soften** |
| ~70% reach; CVR +0.5%; ATC +0.48%; BTB ~$18.9M | product | **Deck — verify** |

---

## 16. Sources

**Core:** [Cross-Class Issues](https://docs.google.com/document/d/14YeuQAca4nu9TAjIR41JoTd8EQ3oj_5CdaGfpLXyh48) · [Action Plan](https://docs.google.com/document/d/1B0_SLnbhL5Q7t7loy1EKEMsKaG0QC7ZUz1_3P-3QuC0) · [Job Issue](https://docs.google.com/document/d/1uRxvfURGADfIowk4yGAk5rC2igDxcoDsCAZegGfhrw0) · [SKU-SKU](https://docs.google.com/document/d/1xLEiBCtxziGab6929Lwxz5hq7U3GgbwYNazyeDX0Nrk)
**Miro:** [worker flow](https://miro.com/app/board/uXjVKOE-600=/) · [bottlenecks](https://miro.com/app/board/uXjVKNuuEw4=/) · [SKU-SKU HLD](https://miro.com/app/board/uXjVKzCVhYg=/) · [overall](https://miro.com/app/board/uXjVPDnsy1Y=/)
**Architecture/later:** [CPS Reimagined](https://docs.google.com/document/d/10xUtIl7Iii5WlF882_dgcvSrOeba39yAEYPF7DdW75s) · [Create Related Item API](https://docs.google.com/document/d/1NpMI-5lRLifhHL7R9hLq60C9LR-Kdt_GhBf-Gs73zl4) · [MsSql Migration](https://docs.google.com/document/d/1Sy5g1LtMXrniT4asEqYcLJdcsL8PI5mPC1Yn4SUXIj0) · repo `docs/system_architecture.md`, `docs/rfc-ri-legacy-cleanup-sql-to-gbq.md`
**Serving/ops (Siddhant):** [KT](https://docs.google.com/document/d/1zAUWhOrSFz8FCFaEdtXK4UMicA5bElehmZE-5R7qmVU) · [KT Final](https://docs.google.com/document/d/1BH3bVv1he-29T8-bJwyemTTgDByXpFriE3iIjP7LeW4) · [CCT playbook](https://docs.google.com/document/d/1kiCT4FFaXYCuA7h3gFuQzcB8YjzW_-t3pRrnMo5x11g)
**PPTs:** [Related Items 101](https://docs.google.com/presentation/d/1AeVDVlMOO_fxurAXT6DR8VYZFg3n7B8Mm4nGsZhDz5A) · [P13N KS](https://docs.google.com/presentation/d/1Hz-eeoUMLW8IppnUK8xFq-JXlB_bLldjmAxj44DyK_g) · [CF OE Review](https://docs.google.com/presentation/d/16xMJRWFe-C3z--Gfcq4DynLMfD6SIEZp7liRONc7e9k) · [Class Recommender](https://docs.google.com/presentation/d/1lStogP8uNbjLMAUmwgFaJJCumpCUZlgH)
**Jira:** CPG-109/136/149/169/172/173/179/187/219; CPG-1180; later CPG-1236/1852/1946.
**Dashboards:** Datadog `5r8-vfv-9bz`; Kafka lag `w43-cb2-enj` topic `upxsellcreaterelateditemsbatchmessagequeue`.

---

## 17. Day-before checklist

- [ ] Draw the 7 steps + two Kafka topics + single consumer group from memory.
- [ ] Explain `CommitFailedException` → detach → 3-day expiry in 60s, incl. heartbeat vs poll interval.
- [ ] Recite the partition math (producer/consumer rate → ~30, shipped 20).
- [ ] Explain "push down joins, pull up row-wise parsing" and the `varchar→numeric` fix.
- [ ] Say the lever order in one breath.
- [ ] Name your slice vs Siddhant's.
- [ ] Flag one thing still broken (priority topics / Aerospike item TTL / event-driven FULL).
- [ ] Mark deck numbers "approximately"; never claim Phase 3 shipped.
