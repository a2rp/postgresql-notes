# PostgreSQL Notes

A beginner-friendly, hands-on learning path for PostgreSQL, from your first SQL query through database design, application integration, performance, security, and administration. The course follows a practical order: learn to query and model data first, then study programming and production operations.

## Who these notes are for

These notes are for learners new to PostgreSQL or relational databases. Basic computer and command-line familiarity is helpful. Programming experience is useful for the application and PL/pgSQL chapters, but the early SQL lessons can be studied first.

## How to use the course

1. Work through the chapters in order and run SQL in a disposable local or learning database.
2. Use a non-administrator account for routine exercises. Never run destructive examples against production data.
3. Type examples yourself, change inputs, and inspect results. Try every exercise and challenge before checking its answer once chapter content is added.
4. PostgreSQL versions and extensions differ. Check the official documentation for the server version you use before relying on version-specific features.
5. Keep database credentials out of source code and public repositories. Back up data before schema or migration experiments.

## Course contents

### Foundations and everyday SQL

1. [Introduction to PostgreSQL and relational databases](chapters/001-introduction-to-postgresql-and-relational-databases.md)
2. [Installing PostgreSQL and setting up a lab](chapters/002-installing-postgresql-and-setting-up-a-lab.md)
3. [Server clusters, databases, and schemas](chapters/003-server-clusters-databases-and-schemas.md)
4. [Connecting with psql and pgAdmin](chapters/004-connecting-with-psql-and-pgadmin.md)
5. [Learning schema and practice data](chapters/005-learning-schema-and-practice-data.md)
6. [SQL basics and expressions](chapters/006-sql-basics-and-expressions.md)
7. [Data types, NULL, and type casts](chapters/007-data-types-null-and-type-casts.md)
8. [SELECT, filtering, sorting, and LIMIT](chapters/008-select-filter-sort-and-limit.md)
9. [Functions, operators, and date/time](chapters/009-functions-operators-and-date-time.md)
10. [Inserting data and returning results](chapters/010-inserting-data-and-returning-results.md)
11. [Updates, deletes, upserts, and RETURNING](chapters/011-updates-deletes-upserts-and-returning.md)

### Data modeling and advanced queries

12. [Constraints and data integrity](chapters/012-constraints-and-data-integrity.md)
13. [Schema design and normalization](chapters/013-schema-design-and-normalization.md)
14. [Joins and relationships](chapters/014-joins-and-relationships.md)
15. [Aggregation, grouping, and HAVING](chapters/015-aggregation-grouping-and-having.md)
16. [Subqueries, CTEs, and set operations](chapters/016-subqueries-ctes-and-set-operations.md)
17. [Window functions](chapters/017-window-functions.md)
18. [Views and materialized views](chapters/018-views-and-materialized-views.md)
19. [Identity columns and sequences](chapters/019-identity-columns-and-sequences.md)
20. [Indexes and index types](chapters/020-indexes-and-index-types.md)
21. [EXPLAIN plans and query tuning](chapters/021-explain-plans-and-query-tuning.md)

### Transactions and database programming

22. [Transactions and ACID](chapters/022-transactions-and-acid.md)
23. [Concurrency, MVCC, and locks](chapters/023-concurrency-mvcc-and-locks.md)
24. [PL/pgSQL fundamentals](chapters/024-plpgsql-fundamentals.md)
25. [Functions, procedures, and dynamic SQL](chapters/025-functions-procedures-and-dynamic-sql.md)
26. [Triggers and event functions](chapters/026-triggers-and-event-functions.md)
27. [JSON and JSONB](chapters/027-json-and-jsonb.md)
28. [Arrays, enums, and range types](chapters/028-arrays-enums-and-range-types.md)
29. [Full-text search](chapters/029-full-text-search.md)
30. [Roles, privileges, and row-level security](chapters/030-roles-privileges-and-row-level-security.md)
31. [Extensions and contrib modules](chapters/031-extensions-and-contrib-modules.md)
32. [Application integration with Node.js](chapters/032-application-integration-with-nodejs.md)
33. [Schema migrations and testing](chapters/033-schema-migrations-and-testing.md)

### Administration, reliability, and projects

34. [VACUUM, ANALYZE, and autovacuum](chapters/034-vacuum-analyze-and-autovacuum.md)
35. [Backup, restore, and point-in-time recovery](chapters/035-backup-restore-and-point-in-time-recovery.md)
36. [Server configuration, connections, and logging](chapters/036-server-configuration-connections-and-logging.md)
37. [Monitoring, catalogs, and statistics](chapters/037-monitoring-catalogs-and-statistics.md)
38. [Table partitioning](chapters/038-table-partitioning.md)
39. [Replication, high availability, and failover](chapters/039-replication-high-availability-and-failover.md)
40. [Import, export, and foreign data wrappers](chapters/040-import-export-and-foreign-data-wrappers.md)
41. [Security and secure operations](chapters/041-security-and-secure-operations.md)
42. [Guided projects and capstone](chapters/042-guided-projects-and-capstone.md)
43. [Glossary and reference](chapters/043-glossary-and-reference.md)

## Official documentation

- [PostgreSQL current documentation](https://www.postgresql.org/docs/current/)
- [Tutorial](https://www.postgresql.org/docs/current/tutorial.html) · [SQL language](https://www.postgresql.org/docs/current/sql.html)
- [Server administration](https://www.postgresql.org/docs/current/admin.html) · [PL/pgSQL](https://www.postgresql.org/docs/current/plpgsql.html)
- [Backup and restore](https://www.postgresql.org/docs/current/backup.html) · [High availability and replication](https://www.postgresql.org/docs/current/high-availability.html)

## License

These notes are distributed under the MIT License. See [LICENSE](LICENSE).
