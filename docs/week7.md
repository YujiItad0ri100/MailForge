# Week 7 — Scaling, Search, and Performance

**Goal:** Establish measured performance baselines, improve the most important database queries, run multiple workers safely, and add practical PostgreSQL full-text search without introducing an unnecessary search cluster.

**Time budget:** ~20 hours, solo (about 3 hours/day across 6–7 days).

## Exit Criteria

- Three or more worker instances can process deliveries concurrently without duplicate internal effects or unsafe lease ownership.
- A repeatable k6 workload measures throughput, error rate, queue age, and P50/P95/P99 latency.
- Mailbox, delivery-claim, and search queries are measured with representative data.
- PostgreSQL indexes are justified by query plans and benchmark results rather than guesswork.
- PostgreSQL full-text search supports practical queries over permitted message fields.
- A GIN index or other chosen index is validated with `EXPLAIN (ANALYZE, BUFFERS)`.
- Search is rebuildable/consistent with the source-of-truth database, and indexing lag is documented if asynchronous.
- A performance report records hardware, dataset size, concurrency, duration, and test methodology.

## Intentionally Out of Scope

- Redis or OpenSearch unless measurements demonstrate a concrete requirement.
- Kubernetes and auto-scaling infrastructure.
- Reporting benchmark numbers without workload and machine details.
- Premature optimization that weakens correctness or authorization.

## Day-by-Day Plan

### Day 1 — Workload Model and Baseline (~3 hours)

**Tasks:**
- Define representative scenarios: mailbox listing, message read, send acceptance, worker throughput, and search.
- Generate a realistic synthetic dataset with multiple users, messages, recipients, and delivery states.
- Record machine/runtime/database configuration and dataset size.
- Add or configure k6 scripts for the API scenarios.
- Capture baseline throughput, error rate, and latency percentiles.

**Done when:** The baseline workload is repeatable and its environment and results are documented.

### Day 2 — PostgreSQL Query Analysis (~3 hours)

**Tasks:**
- Inspect SQL used for inbox, sent, message detail, delivery claiming, and event history.
- Run `EXPLAIN (ANALYZE, BUFFERS)` on representative queries.
- Identify sequential scans, unnecessary sorts, large row counts, and repeated lookups.
- Add or adjust indexes only where evidence supports them.
- Re-run tests to ensure indexes do not alter query semantics or constraints.

**Done when:** The highest-impact queries have reviewed plans and any index change has before/after evidence.

### Day 3 — Concurrent Workers and Database Contention (~3 hours)

**Tasks:**
- Run at least three worker instances against the same queue and database.
- Exercise atomic claims, lease expiry, stale worker updates, and message redelivery.
- Inspect lock waits, transaction duration, and duplicate-effect counters.
- Tune prefetch and worker concurrency using measurements.
- Keep SMTP timeouts shorter than leases and document the limits of lease-based coordination.

**Done when:** Concurrent workers safely process work and contention/throughput trade-offs are documented.

### Day 4 — PostgreSQL Full-Text Search (~3.5 hours)

**Tasks:**
- Define searchable fields and authorization rules for sender, recipient, subject, and body.
- Implement a PostgreSQL text-search vector using appropriate language configuration.
- Add a GIN index and a query API with validation and bounded result sizes.
- Ensure the query always applies the authenticated user's mailbox scope.
- Add tests for ranking, phrase/term behavior, empty input, and cross-user isolation.

**Done when:** Users can search only their authorized messages and the search query uses the intended index for representative data.

### Day 5 — Search Consistency and Pagination (~3 hours)

**Tasks:**
- Decide whether search-vector updates are synchronous with message writes or asynchronously maintained.
- If asynchronous, define retry/rebuild behavior and expose indexing lag where useful.
- Add deterministic pagination and stable tie-breakers to search results.
- Test updates to searchable message fields and deletion/trash visibility rules.
- Measure search latency at increasing dataset sizes.

**Done when:** Search consistency semantics are explicit, tested, and benchmarked.

### Day 6 — Load Test, Tune, and Compare (~3 hours)

**Tasks:**
- Run controlled load tests with increasing concurrency.
- Measure P50, P95, P99, throughput, error rate, queue age, DB CPU, and connection usage where available.
- Compare baseline with optimized queries and multiple workers.
- Identify the current bottleneck before changing pool sizes or concurrency.
- Record limits and avoid presenting one machine's results as universal capacity.

**Done when:** A before/after performance report identifies improvements and remaining bottlenecks.

### Day 7 — Performance Report and Search Documentation (~1.5 hours)

**Tasks:**
- Document workload shape, hardware, dataset, run duration, and exact commands.
- Record query plans, index rationale, search semantics, and worker concurrency settings.
- Add regression checks for key performance-sensitive queries where practical.
- Run the full functional and reliability test suites after tuning.
- Commit the report and note any deferred scaling work.

**Done when:** Another developer can reproduce the benchmark and understand measured system limits.

## Week 7 Deliverables Checklist

- [ ] Synthetic benchmark dataset and workload definition.
- [ ] k6 scripts for API and delivery workloads.
- [ ] Baseline and post-optimization performance reports.
- [ ] Query-plan analysis and justified PostgreSQL indexes.
- [ ] Three-worker concurrency verification.
- [ ] PostgreSQL full-text search API and GIN index.
- [ ] Search authorization, consistency, and pagination tests.
- [ ] Documented worker/database tuning decisions.
- [ ] Reproducible benchmark commands.

## What Comes Next — Week 8 Preview

Week 8 packages MailForge for another engineer to run and evaluate: documentation, architecture diagrams, demo flow, failure demonstrations, security review, and an honest list of limitations.