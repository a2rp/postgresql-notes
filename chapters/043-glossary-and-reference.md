# Chapter 043: Glossary and Reference

## How to use this chapter

Use this glossary while studying the earlier chapters. The SQL snippets below are quick reminders, not a substitute for testing a command in the correct database. Always verify connection context before data-changing work.

## PostgreSQL vocabulary

- **ACID:** Atomicity, Consistency, Isolation, Durability; properties used to describe reliable transactions.
- **Aggregate:** A function such as `count`, `sum`, or `avg` that summarizes multiple input rows.
- **Autovacuum:** Background processes that vacuum tables, refresh statistics, and freeze old transaction IDs.
- **Backup:** A recoverable copy of database data or cluster state.
- **B-tree:** PostgreSQL's common default index type for equality, range, and ordered lookups.
- **Catalog:** System metadata describing database objects and state.
- **Cluster:** In PostgreSQL, the databases managed by one server instance and data directory.
- **CTE:** Common table expression, a named query introduced by WITH.
- **Constraint:** A rule such as PRIMARY KEY, FOREIGN KEY, UNIQUE, NOT NULL, CHECK, or EXCLUDE.
- **Database:** A named container in a PostgreSQL cluster; a connection is attached to one database.
- **DDL:** Data definition language, such as CREATE TABLE and ALTER TABLE.
- **DML:** Data manipulation language, such as INSERT, UPDATE, and DELETE.
- **FDW:** Foreign data wrapper; an interface for accessing external data as foreign tables.
- **Foreign key:** A constraint that requires a value to match a referenced key.
- **GIN:** An inverted index type useful for composite values such as JSONB, arrays, and full-text search.
- **Identity column:** A column whose values are generated from an associated sequence.
- **Index:** A data structure that can accelerate supported queries while using storage and adding write work.
- **Isolation level:** A transaction setting that determines visibility and concurrency guarantees.
- **JSONB:** PostgreSQL's decomposed binary JSON type, designed for processing and indexing.
- **MVCC:** Multiversion Concurrency Control; PostgreSQL's row-version and snapshot mechanism.
- **NULL:** A marker for missing or unknown data; it is not zero, false, or an empty string.
- **Partition:** A physical child table of a partitioned parent table.
- **Primary key:** A unique, non-NULL identifier for table rows.
- **psql:** PostgreSQL's interactive command-line client.
- **RLS:** Row-Level Security; policies that control which rows a role may see or modify.
- **Role:** A PostgreSQL identity that can log in, own objects, receive privileges, or group permissions.
- **Schema:** A namespace inside a database containing objects such as tables, views, and functions.
- **Sequence:** An object that atomically generates numeric values, commonly for identity columns.
- **SQL:** Structured Query Language, used to define, query, and modify relational data.
- **Tsvector/tsquery:** PostgreSQL full-text search document and query representations.
- **Transaction:** A group of statements committed or rolled back as one unit.
- **Trigger:** A function invoked automatically by a database event.
- **View:** A stored query definition that behaves like a table in queries.
- **WAL:** Write-Ahead Log; records changes for crash recovery and replication.

## psql quick reference

| Command | What it does |
| --- | --- |
| `\l` | List databases |
| `\c database_name` | Connect to a database |
| `\dn` | List schemas |
| `\dt schema.*` | List tables in a schema |
| `\d schema.table` | Describe a relation |
| `\di schema.*` | List indexes |
| `\du` | List roles |
| `\dp schema.*` | Show table privileges |
| `\conninfo` | Show connection details |
| `\h SELECT` | SQL help |
| `\?` | psql command help |
| `\q` | Quit |

Backslash commands are psql features, not SQL statements. Their exact behavior can differ by psql version; use `\?` for local help.

## SQL quick reference

### Read

```sql
SELECT column_a, column_b
FROM schema_name.table_name
WHERE condition
ORDER BY column_a
LIMIT 20;
```

### Insert and get generated values

```sql
INSERT INTO schema_name.table_name (column_a)
VALUES ('example')
RETURNING id;
```

### Update safely

```sql
SELECT id, status FROM schema_name.table_name WHERE id = 10;

UPDATE schema_name.table_name
SET status = 'complete'
WHERE id = 10
RETURNING id, status;
```

### Delete safely

```sql
SELECT id FROM schema_name.table_name WHERE obsolete = true;

DELETE FROM schema_name.table_name
WHERE obsolete = true
RETURNING id;
```

Preview the target rows before a production UPDATE or DELETE. Use a transaction when an operation requires review or multiple statements.

### NULL and missing values

```sql
WHERE optional_value IS NULL
WHERE optional_value IS NOT NULL
```

Do not use `= NULL`.

### Join

```sql
SELECT a.id, b.label
FROM schema_a.items AS a
JOIN schema_b.labels AS b ON b.id = a.label_id;
```

### Aggregate

```sql
SELECT category_id, count(*) AS item_count
FROM schema_name.items
GROUP BY category_id
HAVING count(*) > 1;
```

### Transaction

```sql
BEGIN;
-- inspect and perform related changes
COMMIT;
-- or use ROLLBACK instead of COMMIT
```

## Common errors and first checks

| Symptom | First checks |
| --- | --- |
| Connection refused | Is the server running? Is host/port correct? |
| Authentication failed | Is role/password correct? Does pg_hba.conf allow this client? |
| Relation does not exist | Correct database/schema/search_path? Exact object spelling? |
| Permission denied | Database CONNECT, schema USAGE, and object privileges? |
| Unique violation | Does the row already exist? Is the conflict key correct? |
| Foreign-key violation | Does the referenced row exist? Is delete/update allowed? |
| Check violation | Which value violates the declared rule? |
| Serialization failure | Roll back and retry the whole transaction if safe. |
| Slow query | Capture EXPLAIN ANALYZE carefully with representative data. |
| Disk growth | Check WAL, replication slots, logs, backups, and table/index growth. |

## Final review exercises

1. Explain the hierarchy from server cluster to database, schema, and table.
2. Write a query that returns the current database and role.
3. Find NULL values in a column.
4. Explain why identity values can contain gaps.
5. What is the difference between a view and materialized view?
6. Name two ways to protect an UPDATE from affecting unintended rows.
7. Why are backups and replicas not interchangeable?
8. Which commands should you inspect before a production destructive operation?

## Answer key

1. A server instance manages a cluster of databases; each database contains schemas; schemas contain tables and other objects.
2. `SELECT current_database(), current_user;`
3. `WHERE column_name IS NULL`.
4. Sequence values are not rolled back and may be allocated concurrently or lost after failures.
5. A view stores a query definition and reads current source data; a materialized view stores results and must be refreshed.
6. Preview with SELECT using the same WHERE condition, use a transaction/RETURNING, verify target row count, and use a backup/recovery plan.
7. Replicas can mirror mistakes and usually represent current state; backups preserve recovery points and can restore before the mistake.
8. Inspect the active database/role, exact WHERE predicate, affected rows, constraints/dependencies, transaction plan, and backup/recovery state.

## Course completion checklist

- [ ] Work through the chapters in order, running examples in a disposable database.
- [ ] Recreate the practice schemas from scratch.
- [ ] Complete the exercises before reading each answer key.
- [ ] Build the library capstone and test constraints as a non-owner role.
- [ ] Practice a logical backup and restore.
- [ ] Use EXPLAIN on at least one realistic query.
- [ ] Review the official documentation for your installed PostgreSQL version.
- [ ] Keep credentials and personal data out of public repositories.

## Further reading

- [PostgreSQL Documentation](https://www.postgresql.org/docs/current/)
- [SQL Commands](https://www.postgresql.org/docs/current/sql-commands.html)
- [PostgreSQL Tutorials](https://www.postgresql.org/docs/current/tutorial.html)
