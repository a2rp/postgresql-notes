# Chapter 011: Updates, Deletes, Upserts, and RETURNING

## Learning goals

You will modify rows with UPDATE, remove rows with DELETE, preview changes safely, and use PostgreSQL's upsert syntax when a unique key conflict is expected.

## 1. UPDATE rows

The basic pattern is:

```sql
UPDATE shop.products
SET unit_price = 140.00
WHERE product_name = 'Notebook'
RETURNING product_id, product_name, unit_price;
```

The `WHERE` clause matters. Without it, every row is updated:

```sql
-- Dangerous: changes every product.
UPDATE shop.products SET active = false;
```

Before an important update, run a SELECT with the same predicate:

```sql
SELECT product_id, product_name, unit_price
FROM shop.products
WHERE product_name = 'Notebook';
```

Then update and inspect the RETURNING output. If multiple rows unexpectedly appear, stop and investigate.

You can calculate a new value from the old value:

```sql
UPDATE shop.products
SET unit_price = unit_price * 1.05
WHERE active = true
RETURNING product_name, unit_price;
```

This applies a 5% increase to every active product, so first preview the target rows.

## 2. UPDATE with related data

An UPDATE can use a FROM clause to join a source table:

```sql
UPDATE shop.orders AS o
SET status = 'review'
FROM shop.customers AS c
WHERE c.customer_id = o.customer_id
  AND c.email = 'asha@example.test'
RETURNING o.order_id, o.status;
```

Ensure the join identifies the intended rows. If multiple source rows match one target row, results can be surprising; make join keys unique.

## 3. DELETE rows

```sql
DELETE FROM shop.products
WHERE product_name = 'Old product'
RETURNING product_id, product_name;
```

A DELETE with no WHERE removes all rows. Foreign keys may prevent deletion when other records refer to the row. That is a protection, not an inconvenience to bypass blindly.

Preview first:

```sql
SELECT product_id, product_name
FROM shop.products
WHERE product_name = 'Old product';
```

Then delete in a transaction if the result needs review:

```sql
BEGIN;
DELETE FROM shop.products
WHERE product_name = 'Old product'
RETURNING product_id, product_name;
-- inspect the returned rows
ROLLBACK; -- use COMMIT only when the deletion is correct
```

## 4. Upsert with ON CONFLICT

An **upsert** inserts a row, but if a unique conflict occurs it updates an existing row:

```sql
INSERT INTO shop.customers (full_name, email)
VALUES ('Asha Kumar', 'asha@example.test')
ON CONFLICT (email)
DO UPDATE SET full_name = EXCLUDED.full_name
RETURNING customer_id, full_name, email;
```

- `ON CONFLICT (email)` identifies the unique constraint to handle.
- `EXCLUDED` refers to the row that was proposed for insertion.
- The existing row keeps its original `customer_id`.

Upsert only works when a suitable unique constraint or index exists. Choose the conflict key based on domain rules. Do not update fields just because an insert conflicted; decide which source is authoritative.

For duplicate-ignore behavior:

```sql
INSERT INTO shop.customers (full_name, email)
VALUES ('Asha Kumar', 'asha@example.test')
ON CONFLICT (email) DO NOTHING;
```

## 5. UPDATE only when values differ

An unnecessary update can create extra row versions and trigger side effects. A predicate can avoid updating unchanged values:

```sql
UPDATE shop.customers
SET full_name = 'Asha Kumar'
WHERE email = 'asha@example.test'
  AND full_name IS DISTINCT FROM 'Asha Kumar'
RETURNING customer_id, full_name;
```

`IS DISTINCT FROM` compares values in a NULL-safe way: it treats NULL as a comparable value, unlike ordinary equality.

## 6. Safety checklist

Before UPDATE or DELETE:

1. Confirm the active database and role.
2. Write the intended WHERE clause.
3. Run a SELECT using that same filter.
4. Check the number and identity of matching rows.
5. Use RETURNING to inspect changed rows.
6. Use a transaction when you need a review/rollback opportunity.
7. Commit only after verifying the result.

A transaction is not a substitute for backups or careful targeting.

## Exercises

1. Raise the price of `Notebook` by 10% and return the updated row.
2. Why is UPDATE without WHERE dangerous?
3. Preview all inactive products before deleting one named `Retired item`.
4. What does `EXCLUDED.full_name` refer to in an upsert?
5. What constraint is required for `ON CONFLICT (email)` to work?
6. Use `IS DISTINCT FROM` in a query that finds customers whose name differs from a supplied name, including NULL cases.
7. Why should a DELETE with foreign-key errors not be “fixed” by immediately dropping the constraint?

## Challenges

### Challenge A: Correct a customer's email

Update a customer's email by matching the old unique email. Return the ID and new email. Check that the old email identifies one row first.

### Challenge B: Safe cleanup

In a transaction, delete inactive products that have no order items. Preview the exact candidate set first. Roll back after verifying, unless you intentionally want the cleanup to persist.

### Challenge C: Idempotent import

Write an INSERT for a customer keyed by email. If the email exists, update the full name. Return the row in either case.

## Answer key

1. `UPDATE shop.products SET unit_price = unit_price * 1.10 WHERE product_name = 'Notebook' RETURNING product_id, product_name, unit_price;` Preview the match first.
2. It changes every row because every row matches when there is no filter.
3. `SELECT product_id FROM shop.products WHERE product_name = 'Retired item';`
4. It is the proposed row that failed the insert due to the conflict.
5. A unique constraint or unique index on email is required.
6. `SELECT * FROM shop.customers WHERE full_name IS DISTINCT FROM 'Asha Kumar';`
7. The foreign key may protect referenced data. Determine whether the reference should be retained, reassigned, or removed according to business rules.
8. **Challenge A:** `UPDATE shop.customers SET email = 'asha.new@example.test' WHERE email = 'asha@example.test' RETURNING customer_id, email;`
9. **Challenge B:** Candidate query:
   `SELECT p.product_id, p.product_name FROM shop.products AS p WHERE p.active = false AND NOT EXISTS (SELECT 1 FROM shop.order_items AS oi WHERE oi.product_id = p.product_id);`
   Then begin, delete with the same predicate and RETURNING, inspect, and ROLLBACK.
10. **Challenge C:** `INSERT INTO shop.customers (full_name, email) VALUES ('Asha Kumar', 'asha@example.test') ON CONFLICT (email) DO UPDATE SET full_name = EXCLUDED.full_name RETURNING customer_id, full_name, email;`

## Key takeaways

- UPDATE and DELETE need carefully checked filters.
- Preview target rows with SELECT before changing them.
- RETURNING shows exactly what changed.
- ON CONFLICT relies on a unique key and explicit business rules.
- Transactions help review a change, but do not replace backups or judgment.

## Further reading

- [UPDATE](https://www.postgresql.org/docs/current/sql-update.html)
- [DELETE](https://www.postgresql.org/docs/current/sql-delete.html)
- [INSERT and ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html)
- [Comparison Predicates](https://www.postgresql.org/docs/current/functions-comparison.html)
