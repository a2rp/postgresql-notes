# Chapter 037: Monitoring, Catalogs, and Statistics

## Learning goals

You will inspect active sessions, table/database statistics, system catalogs, and query statistics; learn what monitoring views can and cannot tell you; and use evidence to investigate a problem.

## 1. PostgreSQL catalogs

System catalogs store metadata about databases, schemas, tables, columns, indexes, roles, and other objects. They live in the `pg_catalog` schema and are exposed through tables and views such as `pg_class`, `pg_attribute`, and `pg_database`.

Prefer information schema views for portable metadata where they provide what you need:

```sql
SELECT table_schema, table_name
FROM information_schema.tables
WHERE table_type = 'BASE TABLE'
ORDER BY table_schema, table_name;
```

PostgreSQL-specific catalogs expose richer details. In psql, `\d+` commands are convenient summaries.

## 2. Current activity

Inspect active sessions:

```sql
SELECT pid, usename, datname, state, wait_event_type, wait_event,
       query_start, left(query, 120) AS query_preview
FROM pg_stat_activity
WHERE datname = current_database()
ORDER BY query_start NULLS LAST;
```

The view may require privileges for full query text. Query text can contain sensitive information, so restrict access. An `idle in transaction` session deserves investigation because it may hold locks and old snapshots.

Do not terminate sessions solely because they look old. Identify the application, transaction, and impact first.

## 3. Database and table statistics

Database statistics:

```sql
SELECT datname, numbackends, xact_commit, xact_rollback,
       blks_read, blks_hit, deadlocks
FROM pg_stat_database
WHERE datname = current_database();
```

Table statistics:

```sql
SELECT schemaname, relname, seq_scan, idx_scan,
       n_live_tup, n_dead_tup
FROM pg_stat_user_tables
ORDER BY seq_scan DESC;
```

These counters are cumulative/estimated and have reset behavior. A high sequential scan count is not automatically bad: scans may be appropriate for small tables or queries reading many rows.

## 4. Query-level statistics

The optional `pg_stat_statements` extension tracks normalized query statistics when installed and configured:

```sql
SELECT query, calls, total_exec_time, mean_exec_time, rows
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

Column availability can differ by version. The extension must be installed and may require server configuration/restart. Query text can include sensitive details depending on settings and version; restrict access and follow privacy policy.

Prioritize queries by total time, frequency, latency, and user impact—not only mean time.

## 5. Locks and waits

`pg_locks` shows locks held or awaited. Join it with `pg_stat_activity` to investigate blockers. Managed services may provide dashboards that simplify this.

A wait event says what a backend is waiting for, not necessarily the root cause. Look for the blocking session and transaction age.

## 6. Statistics are not perfect truth

Statistics can be estimates and may reset after restart or manual reset. Monitoring views may be delayed or sampled. Correlate multiple signals:

- application request latency and error rate
- active sessions and wait events
- query statistics
- table/index size and vacuum history
- CPU, memory, storage I/O, and network
- recent deploys or data growth

Avoid making production changes from one metric without context.

## 7. Monitoring checklist

- Know which dashboards and alerts exist.
- Track connection saturation, replication lag, disk capacity, and backup status.
- Protect monitoring data and query text.
- Set alert thresholds based on normal workload and objectives.
- Keep a runbook for common incidents.
- Test monitoring after upgrades and configuration changes.

## Exercises

1. What kind of information lives in PostgreSQL system catalogs?
2. Which view shows active backend sessions?
3. Does a high sequential scan count always indicate a missing index?
4. What does pg_stat_statements require?
5. Why should access to query text be restricted?
6. What is an idle-in-transaction session risk?
7. Name three signals to correlate when investigating slow requests.

## Challenges

### Challenge A: Find long-running activity

Query pg_stat_activity for sessions in the current database with a non-NULL query_start and order by oldest first. Avoid exposing full query text publicly.

### Challenge B: Create a monitoring snapshot

Capture table scan counts and dead tuple estimates for the shop schema. Repeat after running queries and inserts; explain counter changes.

### Challenge C: Incident investigation

Draft a checklist for “API requests are slow”: include app metrics, database sessions/waits, query statistics, resource saturation, and recent changes.

## Answer key

1. Metadata about database objects, columns, constraints, roles, and system state.
2. pg_stat_activity.
3. No. Sequential scans can be optimal for small tables or broad result sets.
4. It must be available/configured on the server and created in a database; some setups require shared preload configuration and restart.
5. Query text may reveal data, identifiers, or application details.
6. It can retain locks and old snapshots, blocking work and delaying vacuum cleanup.
7. Application latency, active/waiting sessions, query stats, I/O/CPU, and recent changes are examples.
8. **Challenge A:** Filter `datname = current_database()` and `query_start IS NOT NULL`, order `query_start ASC`; use limited/authorized query text.
9. **Challenge B:** Counters may increment based on operations; estimates update at maintenance time and are not exact.
10. **Challenge C:** A complete checklist correlates application and PostgreSQL evidence, checks resource bottlenecks and recent deployments, and records safe mitigation/rollback.

## Key takeaways

- Catalogs describe the database; information_schema provides portable metadata.
- pg_stat_activity exposes sessions and waits.
- Statistics are estimates and need context.
- pg_stat_statements helps identify expensive normalized queries.
- Protect query text and investigate root causes before changing settings.

## Further reading

- [Monitoring Database Activity](https://www.postgresql.org/docs/current/monitoring-stats.html)
- [System Catalogs](https://www.postgresql.org/docs/current/catalogs.html)
- [The Information Schema](https://www.postgresql.org/docs/current/information-schema.html)
- [pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html)
