# Chapter 021: EXPLAIN Plans and Query Tuning

## Learning goals

You will read a basic EXPLAIN plan, compare sequential and index scans, use EXPLAIN ANALYZE safely, and follow a measurement-first tuning process.

## 1. What is a query plan?

PostgreSQL's planner chooses a plan for each query. A plan describes operations such as scanning tables, using indexes, joining rows, sorting, and aggregating. The same SQL can have different plans depending on statistics, parameter values, configuration, and table size.

Start with:

```sql
EXPLAIN
SELECT product_name
FROM shop.products
WHERE product_id = 1;
```

EXPLAIN shows the estimated plan; it does not execute the SELECT. A small table may use a sequential scan because reading the whole table is cheap.

## 2. Read the common fields

A plan node often includes:

- **Node type:** for example, Seq Scan, Index Scan, Hash Join, Sort.
- **cost=startup..total:** planner cost units, not milliseconds.
- **rows:** estimated output row count.
- **width:** estimated average row size in bytes.

A Sequential Scan reads a table. An Index Scan uses an index to locate rows and then retrieves table data. A Bitmap Heap Scan combines index matches before visiting heap pages. A Sort orders rows. A Hash Join builds a hash table for one side and probes it with the other.

Do not decide that one node is automatically bad. Context and actual workload matter.

## 3. EXPLAIN ANALYZE executes the query

`EXPLAIN ANALYZE` runs the statement and reports actual row counts and timing:

```sql
EXPLAIN ANALYZE
SELECT product_name
FROM shop.products
WHERE product_id = 1;
```

It is safe for a read-only SELECT, though it still consumes resources. It executes data-changing statements too:

```sql
EXPLAIN ANALYZE
DELETE FROM shop.products WHERE ...;
```

That DELETE actually happens. To inspect a modification without keeping it, use a transaction and roll it back:

```sql
BEGIN;
EXPLAIN ANALYZE
UPDATE shop.products
SET unit_price = unit_price
WHERE product_id = 1;
ROLLBACK;
```

Even rolled-back writes can cause locks and work. Use care on shared systems.

## 4. Estimated versus actual rows

Compare estimated `rows` with actual rows from EXPLAIN ANALYZE. Large differences may mean statistics are stale or data distribution is difficult to estimate. Run ANALYZE in a suitable environment to refresh statistics:

```sql
ANALYZE shop.orders;
```

Do not manually change planner settings just to force a preferred plan without diagnosis.

## 5. Buffer and timing details

`EXPLAIN (ANALYZE, BUFFERS)` adds buffer activity:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT order_id
FROM shop.orders
WHERE customer_id = 1;
```

It helps distinguish cache hits, reads, and work, but timings can vary due to cache state, concurrency, and machine load. Compare repeatable runs and representative data.

The top node's actual time and rows describe the overall result. Plan node times are inclusive in ways that can make adding every node's time misleading.

## 6. A tuning workflow

1. Identify a slow user-visible query using monitoring or a reproducible test.
2. Run it with realistic parameters and data.
3. Capture EXPLAIN ANALYZE and BUFFERS.
4. Check row estimates, filters, joins, sorts, and repeated loops.
5. Check indexes and table statistics.
6. Make one change at a time.
7. Compare behavior and results, not just cost estimates.
8. Re-test under realistic concurrency and keep a rollback plan.

Indexes are not the only fix. The query may return too much data, join on the wrong condition, perform repeated work, or need different data modeling.

## 7. Avoid misleading benchmarks

A query on a three-row practice table cannot prove an index helps at production scale. Caching may make a second run faster. Always note data volume, parameters, server version, and test conditions.

Use EXPLAIN to understand, not as a score. A lower estimated cost does not guarantee a faster user request in every environment.

## Exercises

1. What does plain EXPLAIN do?
2. Does EXPLAIN ANALYZE execute the query?
3. Why can EXPLAIN ANALYZE on UPDATE or DELETE be dangerous?
4. What does a sequential scan do?
5. What might a large difference between estimated and actual row counts suggest?
6. Is planner cost the same as milliseconds?
7. Why is an index not automatically the answer to a slow query?

## Challenges

### Challenge A: Compare plans

Run EXPLAIN and EXPLAIN ANALYZE for a lookup on an indexed primary key. Record node type, estimated rows, actual rows, and time.

### Challenge B: Refresh statistics

Load more sample data in a disposable table, compare estimates before and after ANALYZE, and explain why statistics can matter.

### Challenge C: Reproduce a claim

Write a short experiment note for an index change: query, table size, plan before/after, timing method, and limitations. Do not claim universal performance improvement.

## Answer key

1. It displays the planner's estimated execution plan without running the SELECT.
2. Yes, it executes the statement and reports actual measurements.
3. It performs the modification. The data changes unless you use a safe rollback strategy.
4. It reads table rows to find qualifying results.
5. Statistics may be stale or the data distribution may be difficult for the planner to estimate.
6. No. It is an abstract planner cost unit, not elapsed time.
7. The issue may be query shape, excess rows, join logic, stale statistics, I/O, or write contention; an index can add cost without solving the cause.
8. **Challenge A:** The exact plan depends on data size and environment. A tiny table may still use Seq Scan; record what PostgreSQL actually chooses.
9. **Challenge B:** ANALYZE updates table statistics used by the planner; estimates may improve, but exact outcomes depend on sample and distribution.
10. **Challenge C:** A complete note records reproducible conditions and avoids claiming a universal result from a single run.

## Key takeaways

- EXPLAIN shows the chosen plan; EXPLAIN ANALYZE executes it.
- Plan estimates and actual rows reveal cardinality problems.
- Planner cost is not elapsed milliseconds.
- Tune with realistic data and one measured change at a time.
- Treat data-changing EXPLAIN ANALYZE with special care.

## Further reading

- [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [ANALYZE](https://www.postgresql.org/docs/current/sql-analyze.html)
- [Planner Statistics](https://www.postgresql.org/docs/current/planner-stats.html)
