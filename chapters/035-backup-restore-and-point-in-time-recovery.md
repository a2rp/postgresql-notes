# Chapter 035: Backup, Restore, and Point-in-Time Recovery

## Learning goals

You will create logical backups with pg_dump, restore them with pg_restore or psql, understand physical backups and WAL archiving, and practice verifying a recovery plan.

## 1. A backup is useful only if it restores

A backup is a copy intended for recovery. A successful backup command does not prove that the data can be restored. Regularly restore into an isolated environment and verify the result.

Decide what you need to recover:

- One table or database?
- Roles and global objects?
- A whole server cluster?
- A specific point in time before a mistake?

Different recovery goals require different backup methods.

## 2. Logical backup with pg_dump

Custom archive format supports selective restore:

```sh
pg_dump -h localhost -U postgres -d postgres_learning -Fc -f postgres_learning.dump
```

Restore into a newly created empty database:

```sh
createdb -h localhost -U postgres postgres_learning_restore
pg_restore -h localhost -U postgres -d postgres_learning_restore postgres_learning.dump
```

Plain SQL format can be read and executed by psql:

```sh
pg_dump -h localhost -U postgres -d postgres_learning -f postgres_learning.sql
psql -h localhost -U postgres -d postgres_learning_restore -f postgres_learning.sql
```

Use a secure location for backup files. They can contain personal, confidential, or regulated data.

## 3. Roles and global objects

A database dump does not normally include cluster-wide roles and tablespaces. `pg_dumpall --globals-only` can export global objects:

```sh
pg_dumpall -h localhost -U postgres --globals-only > globals.sql
```

Treat this file as sensitive because role definitions and privilege structure are valuable security information. Handle passwords and restore privileges carefully.

## 4. Restore options

For a custom archive, inspect contents before restoring:

```sh
pg_restore --list postgres_learning.dump
```

Restore selected objects or use options such as `--clean` only after reviewing their effects. A clean restore can drop existing objects and is destructive. Prefer restoring into a fresh database when learning.

If objects are owned by roles absent in the restore environment, you may need a planned ownership/privilege strategy. Do not blindly run as a superuser in production.

## 5. Logical versus physical backups

- **Logical backups** export SQL-level objects/data. They are portable and allow selective restore, but can take longer for very large databases.
- **Physical backups** copy the database cluster's data files and require WAL handling for consistency. They are suited to full-cluster recovery and point-in-time recovery.

Do not copy a live data directory with ordinary file-copy tools and assume it is a valid backup. Use PostgreSQL-supported backup methods or a provider's managed backup system.

## 6. WAL archiving and point-in-time recovery

PostgreSQL's Write-Ahead Log (WAL) records changes. With a base backup plus continuous WAL archiving, an operator can restore to a target time or transaction boundary, subject to correct configuration and retained logs.

PITR requires careful setup before a failure: base backups, archive_command or provider equivalent, retention, restore_command, recovery target, and monitoring. Practice the full procedure in an isolated environment. Configuration details vary by version and platform.

## 7. Backup plan checklist

- Define recovery point objective (RPO): acceptable data loss window.
- Define recovery time objective (RTO): acceptable restore duration.
- Choose logical, physical, managed, or combined backups.
- Encrypt backups in transit and at rest.
- Restrict access and define retention.
- Monitor backup job success and archive lag.
- Test restores periodically and record measured time.
- Keep recovery credentials and instructions available during an outage.
- Protect backups from accidental deletion and ransomware.

## Exercises

1. What does pg_dump create?
2. Which pg_dump format supports flexible object-level restore?
3. Does a normal pg_dump include cluster roles?
4. Why is restoring into a fresh database safer for practice?
5. What is the difference between RPO and RTO?
6. What extra components are needed for point-in-time recovery?
7. Why should a live data directory not be copied with a generic file copy?

## Challenges

### Challenge A: Practice a logical backup

Dump your disposable learning database in custom format, restore it into a new database, and compare table counts.

### Challenge B: Inspect archive contents

Use pg_restore --list and identify the schema, table, and data entries before restoring.

### Challenge C: Recovery drill

Write a runbook for a lost learning database: who runs the restore, where the backup is, how to validate row counts, and what credentials are required (do not write actual secrets).

## Answer key

1. A logical export of database definitions and data in a selected format.
2. Custom archive format `-Fc`.
3. No. Use pg_dumpall globals-only or another documented global-object backup method.
4. It avoids dropping/overwriting existing data and makes the test isolated.
5. RPO is acceptable data loss; RTO is acceptable recovery duration.
6. A valid base backup, continuous WAL archive, correct recovery configuration, retained WAL, and tested restore procedure.
7. A running PostgreSQL data directory may be changing and inconsistent; use supported backup mechanisms.
8. **Challenge A:** Restore to another empty database and compare `\dt`, row counts, and key constraints.
9. **Challenge B:** `pg_restore --list postgres_learning.dump` displays archive entries including schema definitions and table data.
10. **Challenge C:** A good runbook uses a separate restore target, trusted backups, role/extension prerequisites, validation queries, and no plaintext secrets.

## Key takeaways

- Backups need tested restores.
- pg_dump is logical; pg_restore handles custom archives.
- Global roles need separate handling.
- PITR depends on base backups plus WAL retention/archiving.
- Match backup strategy to RPO/RTO and protect backup contents.

## Further reading

- [Backup and Restore](https://www.postgresql.org/docs/current/backup.html)
- [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html)
- [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html)
- [Continuous Archiving and PITR](https://www.postgresql.org/docs/current/continuous-archiving.html)
