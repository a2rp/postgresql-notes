# Chapter 034: VACUUM, ANALYZE, and Autovacuum

## Learning goals

You will understand why PostgreSQL needs VACUUM, distinguish VACUUM from ANALYZE, learn what autovacuum does, and recognize safe maintenance practices.

## 1. Why VACUUM exists

PostgreSQL uses MVCC: UPDATE and DELETE create row-version changes. Old versions cannot be reused until no active transaction can see them. VACUUM scans tables and makes dead tuple space reusable, maintains visibility information, and helps prevent transaction ID wraparound.

Ordinary VACUUM generally makes space reusable inside the table; it does not usually return all that space to the operating system. VACUUM FULL rewrites the table and can return space, but requires stronger locks and extra disk space. Do not use VACUUM FULL as a routine response to every large table.

## 2. ANALYZE updates planner statistics

ANALYZE samples table data and updates statistics used by the query planner:

```sql
ANALYZE shop.orders;
```

VACUUM and ANALYZE solve related but different tasks. PostgreSQL's autovacuum process commonly performs both as needed.

You can run both explicitly:

```sql
VACUUM (ANALYZE) shop.orders;
```

VACUUM cannot run inside a transaction block in its ordinary form. Check client and version behavior before placing maintenance commands in scripts.

## 3. Autovacuum

Autovacuum workers monitor table activity and trigger vacuum/analyze work based on thresholds and configuration. It is essential for routine database health.

Disabling autovacuum globally or per table without a measured, monitored maintenance plan can cause table bloat and transaction ID wraparound risk. Tune only after examining workload, table statistics, logs, and current PostgreSQL recommendations.

## 4. Inspect table maintenance statistics

A basic view:

```sql
SELECT schemaname, relname, n_live_tup, n_dead_tup,
       last_vacuum, last_autovacuum,
       last_analyze, last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;
```

Statistics are estimates and reset behavior depends on configuration/restarts. A large dead tuple estimate is a signal to investigate, not proof that a manual VACUUM FULL is needed.

## 5. Transaction ID wraparound protection

PostgreSQL uses finite transaction ID space and tracks visibility with freezing. Autovacuum performs freezing to prevent wraparound. Monitor warnings and age metrics carefully; wraparound prevention is a critical operational responsibility.

Never ignore anti-wraparound vacuum warnings. Follow official documentation and the managed service's operational guidance.

## 6. Maintenance commands and impact

- `VACUUM table_name`: make dead tuple space reusable and maintain visibility map.
- `ANALYZE table_name`: refresh planner statistics.
- `VACUUM (VERBOSE, ANALYZE) table_name`: show details and analyze.
- `VACUUM FULL table_name`: rewrite table; more disruptive and locking.

Vacuum can compete for I/O. Autovacuum settings are per server and can be overridden per table; changes should be justified with evidence.

## 7. Long transactions matter

A long-running transaction can hold an old snapshot that prevents vacuum from removing row versions still potentially visible to it. Monitor idle-in-transaction sessions and transaction age.

Applications should commit or roll back promptly and avoid keeping a transaction open while waiting for user input or network calls.

## Exercises

1. Why do UPDATE and DELETE create work for VACUUM?
2. Does ordinary VACUUM usually shrink a file and return all space to the OS?
3. What does ANALYZE update?
4. What is autovacuum's role?
5. Why are long-running transactions harmful to vacuum cleanup?
6. What is the operational risk of transaction ID wraparound?
7. Why is VACUUM FULL not the routine first choice?

## Challenges

### Challenge A: Inspect a practice table

Run the pg_stat_user_tables query and identify which columns show recent autovacuum and autoanalyze work.

### Challenge B: Compare statistics

Load/delete rows in a disposable table, compare EXPLAIN estimates before/after ANALYZE, and record what changed.

### Challenge C: Maintenance plan

Write a checklist for investigating a table with many dead tuples before choosing manual maintenance or tuning autovacuum.

## Answer key

1. MVCC leaves old row versions that become dead when no snapshot can see them; vacuum reclaims their space for reuse.
2. Usually no. It makes space reusable within the relation; returning space to the OS generally requires a rewrite or other table-reorganization strategy.
3. It updates statistics used by the query planner.
4. It schedules routine vacuum and analyze work and performs freezing.
5. Old snapshots can keep row versions potentially visible, preventing cleanup and increasing bloat.
6. If not prevented, old transaction IDs can become ambiguous and data visibility could be threatened; PostgreSQL's anti-wraparound mechanisms are critical.
7. It can require strong locks, rewrite the table, and use significant extra disk space.
8. **Challenge A:** `last_autovacuum` and `last_autoanalyze` show most recent automatic maintenance timestamps.
9. **Challenge B:** ANALYZE may improve row estimates after distribution changes, but exact plans depend on sample size and data.
10. **Challenge C:** Check dead/live estimates, last vacuum/analyze, long transactions, write rate, table-specific settings, logs, disk/I/O, and service guidance before changing settings or running disruptive commands.

## Key takeaways

- VACUUM manages dead row versions; ANALYZE refreshes planner statistics.
- Autovacuum is essential and should normally remain enabled.
- Long transactions can delay cleanup.
- VACUUM FULL is disruptive and not routine maintenance.
- Monitor wraparound warnings and follow current operational guidance.

## Further reading

- [Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html)
- [VACUUM](https://www.postgresql.org/docs/current/sql-vacuum.html)
- [ANALYZE](https://www.postgresql.org/docs/current/sql-analyze.html)
- [Monitoring Statistics](https://www.postgresql.org/docs/current/monitoring-stats.html)
