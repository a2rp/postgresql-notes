# Chapter 033: Schema Migrations and Testing

## Learning goals

You will understand why database changes need versioned migrations, write a small forward migration, plan a safe multi-step production change, and test schema and data behavior.

## 1. What is a migration?

A migration is a versioned change to a database schema or data. It lets a team apply changes in a known order across development, test, staging, and production.

A migration tool typically records applied migration IDs in a tracking table. Use one migration system per application and keep migration files in version control.

A basic migration might create a table:

```sql
CREATE TABLE app.projects (
  project_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);
```

Avoid editing an old migration that has already been applied in shared environments. Add a new migration that moves forward.

## 2. Forward-only and rollback plans

A migration should have a clear deployment and recovery plan. Some changes have a simple reverse operation; data transformations may not be reversible without a backup or preserved old values.

Document:

- What changes?
- How long could locks or backfills take?
- Is application code compatible before and after?
- How will success be checked?
- Can the app roll back independently?
- Is restoring a backup required to recover data?

A rollback script is not automatically safe just because it reverses DDL.

## 3. Expand-and-contract for live systems

For a column rename or data-model change, avoid a single abrupt change if old and new application versions may run at the same time.

An expand-and-contract approach:

1. Add the new nullable column or table.
2. Deploy code that can read old and new forms and writes both if needed.
3. Backfill historical rows in controlled batches.
4. Verify no rows are missing the new value.
5. Switch reads to the new representation.
6. Stop old writes, then add stricter constraints.
7. Remove the old column in a later deployment after all code is updated.

The exact order depends on the application and database version. Large backfills should be measured and monitored.

## 4. Constraints on existing tables

Adding a constraint may scan a table and acquire locks. For large tables, PostgreSQL supports workflows such as adding certain constraints as NOT VALID, then validating later:

```sql
ALTER TABLE app.events
ADD CONSTRAINT events_end_after_start
CHECK (ends_at > starts_at) NOT VALID;

ALTER TABLE app.events
VALIDATE CONSTRAINT events_end_after_start;
```

New rows are checked while existing rows are validated later. Confirm the exact constraint type and operational behavior in current docs.

## 5. Testing database behavior

Useful test layers:

- **Unit tests:** test application logic with a controlled database abstraction.
- **Integration tests:** run real SQL against a disposable PostgreSQL database.
- **Migration tests:** apply all migrations from an empty database and upgrade from a prior version.
- **Behavior tests:** verify constraints, transactions, permissions, and edge cases.
- **Performance tests:** test with representative data volume and query patterns.

Mocks cannot prove that PostgreSQL syntax, constraints, locking, or type behavior works. Use real PostgreSQL in integration tests.

## 6. Isolated test data

Use a dedicated test database or ephemeral container. Each test should create known input and clean it up reliably. Transactions can isolate tests, but tests involving multiple connections, commits, or concurrency may require a different strategy.

Do not run test cleanup against a production connection. Make the environment unmistakable and fail fast if the database name is not a test database.

## 7. Migration example workflow

A simple local workflow:

1. Create a migration file such as `20261211_create_projects.sql`.
2. Apply it to a disposable database with your migration tool.
3. Verify the table and constraints.
4. Run application integration tests.
5. Review the migration SQL as code.
6. Deploy in a planned order and monitor.

Do not rely on hand-editing a production database and recreating the change later in a migration.

## Exercises

1. Why should applied migration files usually remain immutable?
2. What is expand-and-contract?
3. Why can a database mock miss important integration failures?
4. What does NOT VALID allow for certain constraints?
5. What should be checked before a data backfill?
6. Why should test cleanup verify the target database?
7. What is the difference between rolling back code and restoring database state?

## Challenges

### Challenge A: Add a required column safely

Plan how to add a required `project_code` to a large live projects table without breaking old app instances. Include backfill and validation steps.

### Challenge B: Migration test

Create a test that starts with an empty database, runs all migrations, and verifies a key constraint exists.

### Challenge C: Review a dangerous migration

Review `ALTER TABLE app.orders ADD COLUMN region text NOT NULL;` on a populated table. Explain what may fail or require a default/backfill and propose a staged plan.

## Answer key

1. Editing an applied migration makes environment histories diverge; a new migration preserves an auditable sequence.
2. Add the new representation first, migrate code/data compatibly, switch usage, and remove the old representation later.
3. A mock may not reproduce PostgreSQL parser, data types, constraints, transaction, and lock behavior.
4. It adds an applicable constraint without immediately validating all old rows, allowing a later explicit validation step for supported constraint cases.
5. Data volume, locks, batching, idempotency, rollback/recovery, and concurrent writes.
6. A mistaken test connection could delete important data; assert database identity and isolate credentials.
7. Code rollback changes application binaries; it does not automatically undo committed data transformations.
8. **Challenge A:** Add nullable column, deploy compatible dual-read/write code, backfill in batches, verify, add/validate NOT NULL constraint, then remove compatibility code in a later release.
9. **Challenge B:** Apply migrations to a fresh ephemeral PostgreSQL instance, inspect catalog or attempt an invalid insert and assert the expected constraint failure.
10. **Challenge C:** Existing rows have no value, so NOT NULL may fail without a default or staged backfill. Add nullable, populate, verify, then enforce NOT NULL.

## Key takeaways

- Migrations are versioned, reviewed database changes.
- Applied migrations should not be rewritten in shared environments.
- Use expand-and-contract for compatible live rollouts.
- Test against real PostgreSQL, especially migrations and constraints.
- Treat backfills, locks, and recovery as part of the change.

## Further reading

- [ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
- [Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
- [pgTAP](https://pgtap.org/documentation.html)
