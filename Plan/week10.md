# Week 10: Search and one performance study

**Exit check:** Search works, and one bottleneck is found, fixed and measured.

## Day 1: Full-text search
- **Build:** Generated `tsvector` of subject and body with GIN; `GET /search` with sender, recipient, date filters.
- **How:** `websearch_to_tsquery`, always joined to the caller's entries.
- **Test:** Cross-user isolation.
- **Done when:** Search is correct.

## Day 2: Search UI
- **Build:** Query, filters, results, paging, empty state.
- **How:** Stable order with ID tie-breaker.
- **Test:** Browser test.
- **Done when:** Usable.

## Day 3: Workload
- **Build:** Seed 1 million messages; k6 scripts.
- **How:** Record hardware, data size, P50, P95, P99, throughput.
- **Test:** Two runs agree closely.
- **Done when:** Baseline saved.

## Day 4: Find bottleneck
- **Build:** Choose one: listing, search or claim throughput.
- **How:** Use `EXPLAIN (ANALYZE, BUFFERS)`, `pg_stat_statements`, CPU profile. Write a hypothesis first.
- **Test:** Reproduce.
- **Done when:** Cause shown with evidence.

## Day 5: Fix
- **Build:** One change at a time.
- **How:** Index, query, batching or pool size.
- **Test:** Sim and chaos still pass.
- **Done when:** Improvement or honest negative result.

## Day 6: Scale workers
- **Build:** 1, 3, 6 workers; per-destination limit and circuit breaker.
- **How:** Plot throughput; return 429 or 503 when backlog is too big.
- **Test:** One dead destination does not stall others.
- **Done when:** Limit of scaling explained.

## Day 7: Report
- **Build:** `docs/reports/performance.md`.
- **How:** Before/after graphs and commands.
- **Test:** Rerun.
- **Done when:** Reproducible.
