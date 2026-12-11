# Chapter 038: Table Partitioning

## Learning goals

You will understand declarative partitioning, compare range/list/hash partitioning, create a range-partitioned table, and learn the operational trade-offs.

## 1. What is partitioning?

Partitioning divides one logical table into smaller physical partitions based on a key. Applications query the parent table; PostgreSQL routes rows and can skip partitions that cannot match a query (partition pruning).

Partitioning helps when very large tables have access patterns that align with the partition key or when lifecycle operations can be done per partition. It is not a general replacement for indexes and does not automatically make every query faster.

## 2. Partitioning strategies

- **RANGE:** ranges such as dates or numeric intervals; common for time-series data.
- **LIST:** explicit categories such as region codes.
- **HASH:** distributes rows into a fixed number of partitions by hash.

Choose a key that is commonly filtered and gives a manageable number of partitions. Too many tiny partitions add planning and maintenance overhead.

## 3. Create a range-partitioned table

```sql
CREATE TABLE practice.events (
  event_id bigint GENERATED ALWAYS AS IDENTITY,
  occurred_at timestamptz NOT NULL,
  event_type text NOT NULL,
  payload jsonb NOT NULL DEFAULT '{}'::jsonb
) PARTITION BY RANGE (occurred_at);

CREATE TABLE practice.events_2026_12
  PARTITION OF practice.events
  FOR VALUES FROM ('2026-12-01 00:00:00+00')
               TO ('2027-01-01 00:00:00+00');

CREATE TABLE practice.events_2027_01
  PARTITION OF practice.events
  FOR VALUES FROM ('2027-01-01 00:00:00+00')
               TO ('2027-02-01 00:00:00+00');
```

The lower bound is inclusive and upper bound exclusive. Insert through the parent:

```sql
INSERT INTO practice.events (occurred_at, event_type)
VALUES ('2026-12-11 12:00:00+00', 'login');
```

PostgreSQL routes the row to the matching partition. If no partition or default partition accepts it, insertion fails.

## 4. Partition key and constraints

Unique and primary-key constraints on a partitioned table generally must include all partition key columns because uniqueness is enforced across partitions through partition-local indexes. Check the exact version and design restrictions before choosing keys.

A partitioned parent is a logical table; storage and indexes exist on partitions. Adding an index to the parent can create matching partition indexes, subject to version behavior.

## 5. Partition pruning

A query filtering on the partition key can skip irrelevant partitions:

```sql
EXPLAIN
SELECT count(*)
FROM practice.events
WHERE occurred_at >= '2026-12-01 00:00:00+00'
  AND occurred_at <  '2027-01-01 00:00:00+00';
```

Inspect the plan for pruning. Functions or casts on the key can make pruning less obvious depending on expression and planner capability. Keep predicates directly comparable to the partition key where practical.

## 6. Lifecycle management

Time partitions can simplify retention: detach or drop an old partition instead of deleting millions of rows. Dropping is destructive. Export or archive data first if required.

For large data loads, create a standalone table, load and validate it, then attach it as a partition. Attaching validates constraints and can require locks; plan the operation.

A default partition can catch out-of-range rows, but it may need cleanup before a future partition with overlapping bounds can be attached.

## 7. When not to partition

Avoid partitioning when:

- The table is small.
- Queries do not filter on a useful partition key.
- Partition count would become enormous.
- Operational automation cannot manage creation, monitoring, and retention.
- Ordinary indexes already meet the performance requirement.

Benchmark representative queries and inserts before adopting partitioning.

## Exercises

1. What is partition pruning?
2. Which strategy fits monthly event timestamps?
3. In a range partition, are the upper bounds inclusive?
4. Why can a missing partition cause INSERT failure?
5. What limitation often applies to a unique constraint on a partitioned table?
6. Does partitioning automatically improve every query?
7. Why may dropping a partition be operationally convenient for retention?

## Challenges

### Challenge A: Build monthly partitions

Create a parent table partitioned by a date/timestamp and two adjacent monthly partitions using inclusive-lower/exclusive-upper bounds.

### Challenge B: Check pruning

Run EXPLAIN on a query restricted to one month and inspect whether other partitions are scanned.

### Challenge C: Retention plan

Design a safe process to remove data older than one year: archive, verify, detach/drop, and monitor. Include timezone/calendar boundary assumptions.

## Answer key

1. The planner skips partitions whose bounds cannot contain any matching rows.
2. RANGE.
3. No. The lower bound is inclusive and the upper bound is exclusive in the example.
4. No child partition covers the inserted key and no suitable default partition exists.
5. A partitioned unique/primary key generally needs to include the partition key so uniqueness can be enforced across partitions.
6. No. It adds complexity and helps only when workload and data align with the partition key.
7. Dropping/detaching a partition can remove a large bounded data range more efficiently than row-by-row DELETE.
8. **Challenge A:** Use `PARTITION BY RANGE (occurred_at)` and create consecutive monthly partitions.
9. **Challenge B:** A plan may show only the selected child partition; exact display depends on PostgreSQL version and planning/execution settings.
10. **Challenge C:** Export/verify required archive, compute cutoff in the intended time zone, detach/drop only after approval/retention checks, and confirm backups and monitoring.

## Key takeaways

- Partitioning keeps one logical table while organizing physical data into partitions.
- RANGE, LIST, and HASH solve different distribution needs.
- Queries benefit when predicates align with the partition key.
- Unique constraints and partition lifecycle have design constraints.
- Measure and automate partition maintenance before adopting it.

## Further reading

- [Table Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)
- [Partition Pruning](https://www.postgresql.org/docs/current/ddl-partitioning.html#DDL-PARTITION-PRUNING)
- [CREATE TABLE](https://www.postgresql.org/docs/current/sql-createtable.html)
