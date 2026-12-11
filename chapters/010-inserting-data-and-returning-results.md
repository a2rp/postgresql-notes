# Chapter 010: Inserting Data and Returning Results

## Learning goals

You will add rows with `INSERT`, specify target columns, insert multiple rows, use defaults, capture generated values with `RETURNING`, and load rows from a query.

## 1. INSERT one row

Always name the target columns unless there is a strong reason not to. This protects your statement from column-order changes:

```sql
INSERT INTO shop.products (product_name, unit_price)
VALUES ('Pencil', 12.50);
```

The identity column `product_id` is generated automatically, `active` receives its default `true`, and the price check is enforced.

If you omit a column without a default, PostgreSQL uses NULL if allowed; otherwise it raises a not-null violation.

## 2. See what was inserted

Use `RETURNING` to get generated identifiers or other stored values:

```sql
INSERT INTO shop.products (product_name, unit_price)
VALUES ('Color pencils', 95.00)
RETURNING product_id, product_name, unit_price, active;
```

This is safer than assuming the identity value is the next number. Identity sequences can have gaps because transactions roll back or requests consume values. Do not treat generated IDs as gapless counters.

`RETURNING` works with INSERT and also with UPDATE and DELETE. Later chapters use those forms.

## 3. Insert multiple rows

```sql
INSERT INTO shop.products (product_name, unit_price)
VALUES
  ('Eraser', 15.00),
  ('Ruler', 30.00),
  ('Folder', 55.00)
RETURNING product_id, product_name;
```

One statement inserts several rows. If a row violates a constraint, the statement fails as a unit, so correct invalid input before retrying.

## 4. Use DEFAULT explicitly

You can request a default for one column:

```sql
INSERT INTO shop.orders (customer_id, status)
VALUES (1, DEFAULT)
RETURNING order_id, status;
```

You can also omit the `status` column and its default applies. Explicit `NULL` is different: it does not mean DEFAULT and may fail if the column is NOT NULL.

## 5. Insert from a query

Populate one table from rows selected elsewhere:

```sql
INSERT INTO shop.products (product_name, unit_price)
SELECT 'Clearance: ' || product_name, unit_price * 0.80
FROM shop.products
WHERE active = false
RETURNING product_id, product_name, unit_price;
```

The SELECT must produce the same number of values and compatible types as the target column list. Be careful with statements that read and write the same table: verify the filter and result before executing.

## 6. ON CONFLICT (intro)

A unique constraint may reject a duplicate. PostgreSQL supports `ON CONFLICT` to handle that case:

```sql
INSERT INTO shop.customers (full_name, email)
VALUES ('Asha Kumar', 'asha@example.test')
ON CONFLICT (email) DO NOTHING
RETURNING customer_id, email;
```

If a conflict occurs and the action is `DO NOTHING`, no row is returned for that conflicting input. Do not use conflict handling to hide data errors without deciding which record should win. Chapter 011 explores upserts.

## 7. Transactions and partial failure

A single INSERT statement is atomic: it either succeeds or fails. If it is part of a larger transaction, other statements in that transaction can also be rolled back. If psql reports an error inside an explicit transaction, the transaction is in an aborted state until you roll it back.

For a multi-step workflow:

```sql
BEGIN;
INSERT INTO shop.customers (full_name, email)
VALUES ('Neel Roy', 'neel@example.test')
RETURNING customer_id;
-- use returned ID in the next statement
COMMIT;
```

If a step fails, use `ROLLBACK;` instead of committing partial work. Transactions are explained in detail later.

## 8. Common insertion errors

- **Unique violation:** a duplicate value was supplied for a unique key.
- **Foreign-key violation:** a referenced customer or product does not exist.
- **Check violation:** a rule such as nonnegative price or positive quantity failed.
- **Not-null violation:** a required column received NULL or no default.
- **Type error:** a supplied value cannot be converted to the column's type.

Read the constraint name and detail in the error. Fix the data or statement rather than removing a useful constraint.

## Exercises

1. Insert a product named `Sticky notes` for 39.90 and return its generated ID.
2. Insert three rows with one INSERT statement.
3. What happens if you omit `active` from the product insert?
4. Is `NULL` the same as `DEFAULT`?
5. Why should you not assume that the next identity value is `max(id) + 1`?
6. Insert a customer and retrieve `customer_id` without running a second lookup.
7. What does `ON CONFLICT DO NOTHING` do to a duplicate row?

## Challenges

### Challenge A: Add an order safely

Insert an order for a customer found by email, returning the generated `order_id`. Do not hard-code the customer ID.

### Challenge B: Bulk insert

Insert two new products in one statement and return their IDs and names.

### Challenge C: Explore a failed constraint

In your disposable database, attempt to insert a product with a negative price. Observe the check constraint error. Do not remove the constraint. Then insert a valid price.

## Answer key

1. `INSERT INTO shop.products (product_name, unit_price) VALUES ('Sticky notes', 39.90) RETURNING product_id;`
2. Use a multi-row `VALUES` list, for example `VALUES ('A', 1.00), ('B', 2.00), ('C', 3.00)`.
3. PostgreSQL applies the column default `true`.
4. No. DEFAULT asks PostgreSQL to apply the configured default; NULL supplies a missing value.
5. Sequence/identity values can have gaps and are not promised to be contiguous; concurrent inserts and rollbacks also make assumptions unsafe.
6. `INSERT INTO shop.customers (full_name, email) VALUES ('Neel Roy', 'neel@example.test') RETURNING customer_id;`
7. The conflicting insert is skipped. It does not update the existing row, and the skipped row does not appear in RETURNING.
8. **Challenge A:** `INSERT INTO shop.orders (customer_id) SELECT customer_id FROM shop.customers WHERE email = 'asha@example.test' RETURNING order_id, customer_id;` Ensure the email identifies one customer.
9. **Challenge B:** `INSERT INTO shop.products (product_name, unit_price) VALUES ('Tape', 25.00), ('Glue', 40.00) RETURNING product_id, product_name;`
10. **Challenge C:** The negative price is rejected by `products_unit_price_check` (exact generated name may differ). A nonnegative price succeeds.

## Key takeaways

- List target columns explicitly in INSERT.
- Use RETURNING for IDs and stored values.
- Identity values are unique identifiers, not gapless numbering.
- Defaults are different from explicit NULL.
- Constraints are feedback that protects data quality.

## Further reading

- [INSERT](https://www.postgresql.org/docs/current/sql-insert.html)
- [Identity Columns](https://www.postgresql.org/docs/current/ddl-identity-columns.html)
- [Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
