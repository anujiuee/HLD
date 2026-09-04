# Related Items — 35-Minute Interview Script (minute-by-minute)
**Speaker:** Anuj Arora · **Partner:** Siddhant Panda
**Role target:** Senior SDE 3 (Backend)
**Use:** Rehearse out loud. `SAY:` = words to speak. `[WB]` = whiteboard. `IF ASKED:` = drop-in depth. `→` = transition line.
**Golden rules:** signpost before every section · one idea per sentence · pause after each block for questions · reframe "symptom vs disease" whenever they ask "why slow?" · never invent a mechanism.
**Time map**
| Min | Section |
|---|---|
| 0–1 | Intro + framing |
| 1–4 | Why merchandising owns it + the use case |
| 4–8 | How it used to work (architecture, abstracted) |
| 8–12 | Rules ↔ Kafka: how a rule becomes millions of edges |
| 12–17 | The problem + root cause (tech in-depth) |
| 17–25 | Improvements in depth (phased) |
| 25–29 | SQL optimizations (deep) |
| 29–32 | Kafka fine-tuning (deep) |
| 32–34 | Kafka ordering discussion |
| 34–35 | Dollar impact + revenue + close |
Narration is ~28 min; the rest absorbs interruptions. If they grill early, sacrifice Sections in this order: SQL deep → Kafka deep → ordering (you still keep the story + impact).
---
## MIN 0–1 · Intro + framing
`SAY:` "The most advanced system I owned at Wayfair is **Related Items**. Let me structure it: first the business use case and why merchandising owns it, then how the system worked, then how it was breaking and the real root cause, then the improvements I drove — including the SQL and Kafka work — and finally the dollar impact. Please interrupt me anywhere."
`SAY:` "One-line version: it's an **event-driven batch pipeline that turns curated merchandising rules into millions of product-to-product relationships** that power the cross-sell carousels on every product page."
→ "Let me start with why this even exists on the business side."
---
## MIN 1–4 · Why merchandising owns it + the use case
`SAY:` "Related Items is the strip you see under a product — 'buy these together.' The business lever is **average order value**. If you're buying a **$100 sofa, I upsell a $150–200 ottoman**, not a $400 one, because conversion falls off a cliff past a certain delta. If you're buying a **bed, I recommend the mattress and the nightstands** that complete it."
`SAY:` "Now, the important product decision: we did **not** want this to be purely ML-driven. Merch wanted it **curated and controllable**, for three reasons —"
- "**Revenue steering:** merch can push a specific supplier or a house brand like Wayfair Basics for the sharpest margin."
- "**Legal and safety:** some relationships are **legally required** — an anti-tip kit with a dresser, a drain hose with a washer. You cannot leave that to a model."
- "**Trust:** curated pairs are vetted, so we don't show a customer something absurd."
`SAY:` "So the merchandising team writes **rules at the class level**. A rule looks like: *for the bed class, in the $100–200 price band, from these suppliers, attach these targets.* `[WB: 'Rule: Bed class, $100–200 → target set']` My system's job is to take that one human-written rule and **expand it into the actual SKU-to-SKU pairs** that render on site."
→ "That expansion is where all the engineering difficulty is. Let me show you how it worked."
`IF ASKED — "why not ML?":` "We layer ML on top at serving time — the storefront re-ranks by user preference. But the **candidate set** is merch-curated so we control compliance and margin. Curation upstream, personalization downstream."
---
## MIN 4–8 · How it used to work (architecture — abstract the noise)
`SAY:` "I'll keep the architecture at the right altitude and drill where you want. `[WB left→right as I talk]`"
`SAY:` "It's a **batch pipeline** that refreshed on roughly a **2-day cycle**. Five moving parts:"
1. "**Trigger** — a Jenkins job fires a refresh with a **command**: `FULL` (everything), `LEGALLY_REQUIRED` (the ~24 safety rules, every few hours), or `USER_INPUT` (a merch edit in the last hour)."
2. "**API → Kafka** — the API publishes that command onto a **Kafka job topic**."
3. "**Fan-out** — a consumer reads the command and expands it into **one Kafka message per rule mapping** onto a **batch topic**."
4. "**Worker** — the batch consumer, `RelatedItemsCreationService`, takes each mapping and does the heavy lifting: resolve the target SKUs from SQL, then write the relationships to SQL Server — both the **local** tables and the **global** brand-catalog tables."
5. "**Serve** — workers materialize **Aerospike caches**, and **CPS GraphQL** serves the pairs to the product pages, where Related Items show up as a recommendation source."
`SAY (abstraction line — say this deliberately):` "I'm abstracting away the merch tables, the globalization tables, and the cache-warming details — the thing to hold onto is: **one command → many mappings → each mapping is a big SQL job → results cached → served.** And critically, `[WB: circle it]` **all three command types shared one Kafka consumer group and one SQL write path.** That single fact is the entire problem."
→ "Let me connect the rules to Kafka concretely, because that's where the scale explodes."
---
## MIN 8–12 · Rules ↔ Kafka: how one rule becomes millions of edges
`SAY:` "Here's the scale intuition. A rule says 'bed class, $100–200.' The bed class can contain **hundreds of thousands of products**, and each anchor can map to many targets. So **one human rule can expand to a million-plus SKU-to-SKU rows.** We had **~5,300 such mappings**, and the heaviest single mapping I traced wrote **~1.9 million rows and took ~25 minutes.**"
`SAY:` "So Kafka isn't decoration — it's how we **fan out and parallelize** ~5,300 independent, heavy units of work. `[WB: job topic → fan-out → batch topic → N consumers]` The job topic carries the command; the batch topic carries per-mapping messages; a pool of consumers processes them in parallel."
`SAY:` "The intent was sound: decouple triggering from processing, parallelize across partitions, and get everything refreshed within the 2-day window so new offers, price changes, and legal updates land on site."
→ "But at this scale, three things broke at once. And I want to be precise about the root cause, because the obvious answer is wrong."
`IF ASKED — "why 2 days?":` "FULL exists to catch catalog drift — price, tags, active flags — that individual merch edits don't enqueue. The cost is that a slow FULL stamps on the urgent stuff, which is exactly what we fixed."
---
## MIN 12–17 · The problem + root cause (tech in-depth)
`SAY:` "The **symptom** everyone saw was **Kafka lag** and rules not showing on site — in one November sample, only **48% of merch changes landed correctly and 30% were missing entirely.** But I want to state the root cause precisely: **Kafka lag was the symptom. The disease was SQL write-amplification.** Three stacked causes."
`SAY — Cause 1, Kafka rebalance & silent data loss:`
"One consumer group served all three commands. A heavy mapping took **longer than `max.poll.interval.ms`, which was 30 minutes.** So Kafka's coordinator concluded the consumer was dead, **rebalanced the group**, and when the consumer finally tried to commit its offset it got a **`CommitFailedException`** — the partition had already been reassigned. Consumers rolled off one by one. `[WB: consumer detaches]` And the worst part: the **batch topic retention was 3 days**, so once consumers were detached long enough, the undelivered messages **expired**. Those mappings **silently never refreshed** — that's the 30% missing. This is the point most people miss: it wasn't just slow, it was **losing data.**"
`SAY — Cause 2, SQL:`
"For each mapping, the resolve query **self-joined the product-tag table five times** and did **string-to-number casts inside the predicate**, which is plan-hostile and actually **crashed ~10% of mappings** on values like '2 metres' that can't cast to a decimal. Then we wrote **1–2 million rows in single statements**, which timed out under lock."
`SAY — Cause 3, runtime & blindness:`
"The connection pool was **10** for millions of queries — a hidden serializer. Pods were pinned at 8 GB, and a **memory leak drove the cluster to 120–130 GB** and into OOM crash loops. And we were **flying blind** — we logged one status row per batch, not per mapping, so we couldn't even time a single mapping. So step zero had to be observability."
→ "That's why the fix order wasn't arbitrary — it was forced by the system. Let me walk the improvements."
`IF ASKED — "heartbeat vs poll?":` "Heartbeats were fine — those run on a background thread and kept liveness. What breached was `max.poll.interval.ms`, which bounds the **processing** thread. So raising `session.timeout.ms` would not have helped; the fix is making the unit of work smaller and adding parallelism."
---
## MIN 17–25 · Improvements in depth (phased)
`SAY:` "The sequence: **you can't fix what you can't see → stop the OOM → parallelize → fix the SQL → then prioritize.** Five moves."
**1 · Visibility (say ~45s)**
`SAY:` "I added **per-mapping metrics and status rows** in Datadog and Grafana. On-call debugging went from **4–6 hours to 1–2 minutes**, and — just as important — every later change became measurable."
**2 · Stop the bleeding (say ~60s)**
`SAY:` "We fixed the **memory leak** — releasing large result sets we were holding across the loop — and gave the pods headroom, and raised the connection pool from **10 to 20**. Cluster memory went from **120–130 GB to under 25 GB** and stayed stable. I also added an **`IN_QUEUE` status** so the producer stops re-enqueuing a mapping that's already in flight — that killed a duplicate-reprocessing loop and cut **~30% of wasted retries.**"
**3 · Parallelize (say ~45s)**
`SAY:` "We took Kafka **partitions and consumers from 8 to 20**, about 2.5×, so consumer throughput could actually catch the producer. That alone turned 'never completes' into roughly **18 hours.**"
**4 · Fix the SQL (say ~60s — headline it, deep-dive is next section)**
`SAY:` "I collapsed the repeated joins, fixed the typecast crash, and **moved the filtering step out of SQL into in-memory Java** — we fetch a page of candidate products, filter them typed in the service, build the result set, then release it after the response. Heavy query went from **~5 minutes to 1–2 minutes**, and it took load off the shared database. We also **batched the writes** instead of one giant insert. After this, FULL was down to about **9 hours.**"
**5 · Prioritize (say ~45s)**
`SAY:` "Then we separated work by **command urgency** so legal and user-input refreshes ran on their own cadence and were never stuck behind FULL. We introduced **dedicated topics for the high-priority rules**, and separated our **primary markets — US and Canada — from the global markets** like the UK and Ireland, so a sale change in one market couldn't be blocked by a bulk refresh in another."
`SAY — ownership (do not skip):`
"On who did what: **I drove the root-cause analysis, the SQL rewrite, the Kafka and memory tuning, and the dedup status. Siddhant owned the memory-leak fix, the globalization workflow, and the serving and cache playbooks. We paired on the leak and the queue state machine.**"
→ "Let me go one level deeper on the two areas that mattered most — the SQL and the Kafka tuning."
---
## MIN 25–29 · SQL optimizations (deep)
`SAY:` "Three distinct SQL problems, three different fixes."
**A · Plan-hostile resolve query**
`SAY:` "The query that resolved targets for a mapping used a CTE with `ROW_NUMBER() OVER (PARTITION BY anchor, target)` to dedupe, then **self-joined the product-tag table five times** — one join per tag filter — and inside the `WHERE` it ran `ISNUMERIC` plus `CAST(... AS DECIMAL)` on tag values first cleaned with nested `REPLACE`s. Casting strings to decimals inside the predicate is **non-SARGable** — the optimizer can't use indexes, so it's effectively scanning. My fix: **consolidate the similar joins**, and **pull the row-wise filtering into the application** where it's typed and cheap."
`SAY — the principle (say this, it reads senior):` "The rule I applied: **push down to SQL what it's good at — set-based joins — and pull up into the service what it's bad at — row-wise string parsing and conditional filtering.**"
**B · The `varchar → numeric` crash**
`SAY:` "About 10% of mappings threw `Error converting data type varchar to numeric` because tag values carried units — '2 metres', '2 m'. In SQL that **aborts the whole mapping.** Once filtering moved to Java, a bad value became a **parse-and-skip on one product**, not a crash on a million-row job. That single change **recovered 10% of rules** that had never been refreshing."
**C · Million-row write timeouts**
`SAY:` "We were upserting **1.3 million local rows** and **1.9 million global rows** in single statements, holding locks long enough to time out. I moved to **bounded batches — around 1,000 rows** — which stays under the lock and timeout windows. The tradeoff is a bit of checkpoint bookkeeping, which is worth it for reliability."
`SAY — consistency note:` "The reads used `WITH (NOLOCK)` — read-uncommitted — a deliberate throughput-over-strictness call on a shared OLTP database. Defensible for a bulk FULL; if I redid the legal path I'd use snapshot isolation there."
`IF ASKED — "why not just index it?":` "Indexes don't help a non-SARGable predicate — the cast defeats them. You have to remove the cast from the predicate, which is why moving it to the app was the real fix, not a new index."
→ "The other half was Kafka."
---
## MIN 29–32 · Kafka fine-tuning (deep)
`SAY:` "Four levers, and they're **coupled** — you can't pull one in isolation."
**1 · Partition count — sized, not guessed**
`SAY:` "I did the throughput math. The producer pushed ~5,500 messages over 48 hours; the consumer averaged ~15 minutes per message. Dividing producer rate by consumer rate said we needed **roughly 30 partitions.** I shipped **20**, deliberately — because more partitions means more concurrent DB connections, and **SQL Server was the next ceiling.** So I sized Kafka to the database, not to a whiteboard number."
**2 · Consumers match partitions**
`SAY:` "Partitions without consumers do nothing, so we scaled consumers with them and raised the connection pool in proportion. `[WB: partitions ≈ consumers ≈ pool]`"
**3 · The `IN_QUEUE` status (idempotency guard)**
`SAY:` "The producer was re-enqueuing `pending` mappings hourly even when a message was still being processed. The `IN_QUEUE` state made the producer **idempotent** against in-flight work — it's the cheapest 30% we got."
**4 · Priority isolation via topics**
`SAY:` "Finally, dedicated topics so `LEGALLY_REQUIRED` and `USER_INPUT` never share a queue with a giant `FULL` backfill — priority by construction, not by luck."
`IF ASKED — "delivery semantics?":` "**At-least-once with idempotent upserts.** No exactly-once. Re-processing a mapping is a safe upsert, so duplicates are cheap; the real defect was **lost** messages from the 3-day expiry, not duplicates — so at-least-once plus upsert is the right model here."
`IF ASKED — "why not exactly-once?":` "EOS adds transactional-producer overhead for a guarantee we don't need, because the sink is idempotent. I'd rather spend that budget on throughput."
→ "That leads naturally into ordering, which is worth a minute because people assume it matters here and it mostly doesn't."
---
## MIN 32–34 · Kafka ordering discussion
`SAY:` "Kafka only guarantees ordering **within a partition**, not across a topic. The question is whether I need global ordering — and for this workload, **I don't**, with two caveats."
`SAY — why global ordering isn't needed:` "Each **rule mapping is independent** — expanding the bed rule doesn't depend on the sofa rule. So processing them out of order across partitions is fine. That's exactly why partitioning to parallelize is safe here."
`SAY — caveat 1, the partition key:` "What I **do** need is that the **same mapping always lands on the same partition**, so I key messages by **mapping ID**. That gives per-mapping ordering and, importantly, **stops two consumers from processing the same mapping concurrently** and racing on the same rows."
`SAY — caveat 2, local vs global writes:` "Within a mapping there **is** an order: write the **local** relationship rows, then the **global** brand-catalog rows. Today that's sequential in one consumer, which couples global-write latency to the whole unit. The **designed** improvement is to move global writes to their own topic — but then you accept **eventual consistency between local and global per market**, and you'd need a barrier so a market doesn't serve half-updated data. That's the main tradeoff in splitting them."
`SAY — the crisp summary line:` "So: **no global ordering needed, per-mapping ordering enforced by keying on mapping ID, and a deliberate local-before-global order inside each mapping.**"
`IF ASKED — "how would you prevent duplicate concurrent processing without keying?":` "You'd need a distributed lock or a claim in the status table — but keying by mapping ID gives it to you for free via partition stickiness, which is why that's the right design."
→ "Let me close on the business impact."
---
## MIN 34–35 · Dollar impact + revenue + close
`SAY — engineering impact:` "On reliability: the critical-path refresh went from **effectively 2 days or never, to about 2 hours.** FULL lands in **9–12 hours**, legal and user-input in **15–20 minutes**, worker memory dropped from **130 GB to under 25 GB**, and the heavy query from **5 minutes to 1–2.**"
`SAY — business impact (YOUR numbers):` "On the business: a supplier running a sale or a price change used to wait ~2 days for the tool to reflect it, so the revenue drag was large. After these changes we saw an **incremental impact of about $80 million**, the **average order value grew by a significant margin**, and the tool's turnaround time dropped to **2 hours.**"
`SAY — close:` "So in one line: I turned a batch pipeline that was **silently dropping safety-critical merch rules** into one that refreshes them in hours — by recognizing Kafka lag as a symptom and fixing the SQL and memory underneath it, then isolating priority traffic. Happy to go deeper on any layer."
**IF PUSHED — "how was $80M attributed?" (have this ready):**
`SAY:` "That's the business-side figure our merch and analytics partners attribute to a faster, more accurate cross-sell surface — the value of the Related Items / Compatible stream once rules refresh in hours instead of days. It isn't a clean isolated A/B on my change alone. My **directly measured** wins are the reliability numbers: 2 days to 2 hours, 130 GB to under 25 GB, and 5 minutes to 1–2 on the query."
*(That answer keeps the number and shows you understand attribution — which is what they're really testing.)*
---
## Cheat strip (glance during the round)
- **Reframe:** "Kafka lag was the symptom; SQL write-amplification was the disease."
- **Lever order:** see it → stop OOM → parallelize → fix SQL → prioritize.
- **Numbers:** 5,300 mappings · 1.9M rows / 25 min heaviest · 10% varchar crash · 8→20 partitions · pool 10→20 · 130GB→<25GB · 5min→1–2min · FULL never/48h→9–12h · legal/user 15–20min · **~$80M** · AOV up · **2 hours**.
- **Kafka math:** producer/consumer rate → ~30 needed, shipped 20 (DB was the ceiling).
- **Ordering:** no global order; key by mapping ID; local-before-global inside a mapping.
- **Delivery:** at-least-once + idempotent upsert; lost messages (3-day expiry) were the real bug.
- **Ownership:** I = RCA/SQL/Kafka/memory/dedup; Siddhant = leak/globalization/serving playbooks; paired on leak + state machine.
- **$80M defense:** business-partner attribution, not a solo A/B; my measured wins are the latency/memory numbers.
