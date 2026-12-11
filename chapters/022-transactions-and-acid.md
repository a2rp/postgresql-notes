# Chapter 022: Transactions and ACID

## Learning goals

You will group multiple statements into a transaction, use BEGIN/COMMIT/ROLLBACK, understand ACID at a practical level, and avoid leaving a transaction open.

## 1. What is a transaction?

A transaction is a group of database operations treated as one unit. Either the transaction commits all its changes or it rolls them back.

```sql
BEGIN;

UPDATE shop.products
SET unit_price = unit_price + 10
WHERE product_id = 1;

UPDATE shop.products
SET unit_price = unit_price - 10
WHERE product_id = 2;

COMMIT;
```

Use `ROLLBACK;` instead of COMMIT to cancel changes made in the current transaction.

## 2. ACID properties

- **Atomicity:** the transaction succeeds as one unit or its changes are undone.
- **Consistency:** constraints and rules remain satisfied when a transaction commits.
- **Isolation:** concurrent transactions are controlled so they do not observe arbitrary partial work.
- **Durability:** committed changes are designed to survive failures according to PostgreSQL's durability configuration and storage guarantees.

ACID describes behavior and guarantees, not a promise that no operational failure is possible.

## 3. A transfer example

Suppose an application transfers money between two accounts. It must debit one and credit the other together:

```sql
BEGIN;

UPDATE practice.accounts
SET balance = balance - 25
WHERE account_id = 1;

UPDATE practice.accounts
SET balance = balance + 25
WHERE account_id = 2;

COMMIT;
```

A production design must also verify the source account exists, has sufficient funds, both updates affect the expected rows, and the transaction is authorized. Constraints can help prevent invalid balances. This example is only an illustration of atomic grouping.

## 4. Error handling and aborted transactions

If a statement fails inside an explicit transaction, PostgreSQL marks that transaction as aborted. Further statements fail until you roll back:

```sql
BEGIN;
SELECT 1 / 0; -- error
ROLLBACK;
```

In application code, use driver transaction APIs with try/finally or equivalent so connections are rolled back or released after exceptions.

## 5. Savepoints

A savepoint marks a point to which you can partially roll back:

```sql
BEGIN;
INSERT INTO practice.logs(message) VALUES ('started');
SAVEPOINT optional_step;
-- perform optional operation
ROLLBACK TO SAVEPOINT optional_step;
COMMIT;
```

Savepoints do not replace good error handling. They are useful when a transaction has a recoverable sub-step.

## 6. Autocommit and psql

Many clients run each standalone statement in its own transaction by default (autocommit). Explicit BEGIN groups subsequent statements until COMMIT or ROLLBACK. psql supports transaction commands and reports transaction state in its prompt when configured.

Do not leave transactions open while idle. They can hold locks and keep old row versions from being cleaned up, affecting vacuum and other sessions.

## 7. Isolation preview

PostgreSQL supports transaction isolation levels. The default is commonly READ COMMITTED, where each statement sees a snapshot taken at the start of that statement. Higher levels change visibility and may require retrying transactions. Chapter 023 explores concurrency and isolation in detail.

## 8. Review changes before commit

You can use RETURNING to inspect modified rows within a transaction:

```sql
BEGIN;
UPDATE shop.orders
SET status = 'paid'
WHERE order_id = 1
RETURNING order_id, status;

-- Inspect output and related data.
COMMIT;
```

If output is unexpected, run ROLLBACK instead. A transaction helps only when you verify before committing.

## Exercises

1. What do COMMIT and ROLLBACK do?
2. Which ACID property means a multi-step transfer should not be half-applied?
3. What happens after a statement error inside an explicit transaction?
4. What is a savepoint used for?
5. Why are long-idle transactions harmful?
6. How can RETURNING help before committing?
7. Does a transaction automatically validate every business rule? Explain.

## Challenges

### Challenge A: Reversible update

In a transaction, mark one practice order as paid, inspect the RETURNING row, then roll back. Verify the status remained unchanged.

### Challenge B: Atomic pair

Create a disposable two-row table and perform a two-row balance adjustment inside a transaction. Intentionally cause the second update to fail, roll back, and verify both values.

### Challenge C: Application transaction outline

Write pseudocode for a transfer: begin, validate, update both rows, check affected counts, commit; on any error, rollback.

## Answer key

1. COMMIT makes transaction changes permanent; ROLLBACK discards uncommitted changes.
2. Atomicity.
3. The transaction is aborted; issue ROLLBACK or roll back to a savepoint before continuing.
4. To roll back part of a transaction while retaining earlier work in it.
5. They can hold locks and prevent cleanup of old row versions, increasing table bloat and blocking work.
6. It shows which rows and values changed while rollback is still possible.
7. No. Constraints enforce declared rules; application and transaction logic must implement other business requirements.
8. **Challenge A:** BEGIN, UPDATE with a unique order ID and RETURNING, then ROLLBACK; SELECT should show the original status.
9. **Challenge B:** After the error, roll back the transaction; verify both rows match their original values.
10. **Challenge C:** Any outline that rolls back on every failure and commits only after verifying both updates is correct.

## Key takeaways

- Transactions group work atomically.
- COMMIT persists; ROLLBACK discards uncommitted work.
- A failed transaction must be rolled back or recovered to a savepoint.
- Review results before commit and close transactions promptly.
- Constraints, application logic, and isolation work together.

## Further reading

- [Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
- [BEGIN](https://www.postgresql.org/docs/current/sql-begin.html)
- [COMMIT](https://www.postgresql.org/docs/current/sql-commit.html)
- [ROLLBACK](https://www.postgresql.org/docs/current/sql-rollback.html)
- [SAVEPOINT](https://www.postgresql.org/docs/current/sql-savepoint.html)
