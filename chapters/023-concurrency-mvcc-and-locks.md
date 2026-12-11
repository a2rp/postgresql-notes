# Chapter 023: Concurrency, MVCC, and Locks

## Learning goals

You will understand how PostgreSQL handles simultaneous transactions, what MVCC snapshots mean, why row locks are used, and how to recognize and reduce deadlocks.

## 1. Many users can work at once

A database server often handles many sessions concurrently. If two sessions read or update the same row, PostgreSQL must preserve correctness without making every operation wait for every other operation.

PostgreSQL uses **Multiversion Concurrency Control (MVCC)**. Updates create new row versions rather than overwriting the visible version in place. A transaction reads a snapshot according to its isolation level, so it can see a consistent view of committed data.

This also means old row versions need cleanup. VACUUM helps reclaim or reuse space when versions are no longer visible to any active transaction.

## 2. READ COMMITTED snapshots

Under the common READ COMMITTED isolation level, each statement sees rows committed before that statement began. Two SELECT statements in one transaction can see different committed changes if another transaction commits between them.

This is normal behavior. If a workflow requires a stronger stable view, choose an isolation level and retry strategy deliberately.

## 3. Row locks

An UPDATE or DELETE locks affected rows so conflicting changes cannot silently overwrite one another. You can explicitly lock rows:

```sql
BEGIN;
SELECT account_id, balance
FROM practice.accounts
WHERE account_id = 1
FOR UPDATE;
-- perform validated update
COMMIT;
```

`FOR UPDATE` blocks conflicting updates/deletes to those rows until the transaction ends. Use it only when the workflow needs it, and keep transactions short.

A concurrent-safe inventory update can use a conditional update:

```sql
UPDATE practice.inventory
SET quantity = quantity - 1
WHERE item_id = 1
  AND quantity > 0
RETURNING quantity;
```

If no row returns, the item may be missing or out of stock. This avoids a separate read-then-write race for the quantity condition.

## 4. Locks and lock waits

A lock wait means another transaction holds a conflicting lock. Long transactions, forgotten open sessions, and broad updates can create waits.

Inspect activity using PostgreSQL views such as `pg_stat_activity` and lock information in `pg_locks`. Monitoring queries require appropriate permissions. Do not terminate sessions without understanding the impact.

## 5. Deadlocks

A deadlock occurs when transactions wait on each other in a cycle:

- Session A locks row 1 and waits for row 2.
- Session B locks row 2 and waits for row 1.

PostgreSQL detects a deadlock and cancels one transaction. The application should handle the error and may retry the entire transaction when safe.

Reduce deadlocks by acquiring resources in a consistent order, keeping transactions short, and locking only required rows.

## 6. Isolation levels and serialization failures

PostgreSQL supports READ COMMITTED, REPEATABLE READ, and SERIALIZABLE. Higher isolation can prevent anomalies but may raise serialization failures that require retrying a transaction. SERIALIZABLE uses predicate locking and conflict detection; it does not mean all sessions execute one at a time.

Use the isolation level that matches the business invariant and write retry logic for documented transient errors.

## 7. Optimistic concurrency

A version column can detect that a row changed since it was read:

```sql
UPDATE practice.documents
SET body = $1, version = version + 1
WHERE document_id = $2
  AND version = $3
RETURNING version;
```

If no row is returned, another update may have changed the version (or the ID did not exist). The application can ask the user to reload or resolve the conflict.

## Exercises

1. What does MVCC stand for?
2. Under READ COMMITTED, can two SELECT statements in one transaction see different committed states?
3. What does SELECT ... FOR UPDATE do?
4. How can a conditional UPDATE prevent a stock race?
5. What is a deadlock?
6. Why should a transaction be kept short?
7. What should an application do after a serialization failure?

## Challenges

### Challenge A: Simulate two sessions

Open two psql sessions. In session A, begin and update one row without committing. In session B, update the same row. Observe the wait, then commit A and see B continue.

### Challenge B: Avoid overselling

Write one UPDATE that decrements inventory only when quantity is positive and returns the remaining count.

### Challenge C: Optimistic version check

Create a table with a version integer. Read version 1, update using `WHERE version = 1`, then try again with stale version 1 and observe that no row is returned.

## Answer key

1. Multiversion Concurrency Control.
2. Yes. Each statement obtains a new READ COMMITTED snapshot.
3. It locks selected rows against conflicting updates/deletes until transaction end.
4. The condition `quantity > 0` is checked as part of the update; only one successful concurrent decrement can consume the last unit.
5. A cycle of transactions each waiting for a resource held by another.
6. Short transactions hold locks and old row versions for less time, reducing contention and cleanup delay.
7. Roll back and retry the entire transaction if the operation is safe to retry, with bounded backoff and idempotent handling.
8. **Challenge A:** Session B waits while A holds the row lock; committing A allows B to continue. Exact prompt output can vary.
9. **Challenge B:** `UPDATE practice.inventory SET quantity = quantity - 1 WHERE item_id = 1 AND quantity > 0 RETURNING quantity;`
10. **Challenge C:** The first update increments version to 2. A second update with version=1 matches zero rows, signaling stale state.

## Key takeaways

- MVCC lets readers and writers work concurrently using row versions and snapshots.
- Isolation level determines visibility and anomaly guarantees.
- Locks coordinate conflicting writes; long transactions increase contention.
- Deadlocks are detected, and applications should handle safe retries.
- Conditional writes and version columns help avoid race conditions.

## Further reading

- [Concurrency Control](https://www.postgresql.org/docs/current/mvcc.html)
- [Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- [Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [Monitoring Database Activity](https://www.postgresql.org/docs/current/monitoring-stats.html)
