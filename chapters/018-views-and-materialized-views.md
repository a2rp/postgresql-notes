# Chapter 018: Views and Materialized Views

## Learning goals

You will create a view, use it like a table, understand its security and maintenance considerations, and compare it with a materialized view.

## 1. A view is a saved query

A regular view stores a query definition, not a separate copy of its result:

```sql
CREATE VIEW shop.order_line_details AS
SELECT o.order_id, c.full_name AS customer, p.product_name,
       oi.quantity, oi.unit_price,
       oi.quantity * oi.unit_price AS line_total
FROM shop.orders AS o
JOIN shop.customers AS c ON c.customer_id = o.customer_id
JOIN shop.order_items AS oi ON oi.order_id = o.order_id
JOIN shop.products AS p ON p.product_id = oi.product_id;
```

Query it like a table:

```sql
SELECT *
FROM shop.order_line_details
ORDER BY order_id, product_name;
```

The query is evaluated when the view is referenced, so it reflects current underlying data. A simple view may be automatically updatable, but views containing joins, aggregates, or grouping often have restrictions. Do not assume every view supports INSERT, UPDATE, or DELETE.

## 2. Why use a view?

Views can:

- Give a complicated query a reusable name.
- Present friendly column names.
- Hide implementation details from application queries.
- Limit which columns or rows are exposed (alongside correct privileges).
- Provide a stable interface while underlying tables evolve.

A view is not automatically a security boundary. Permissions, ownership, security-invoker/definer options, and row-level security need careful review.

## 3. Replace or remove a view

Change a compatible definition:

```sql
CREATE OR REPLACE VIEW shop.order_line_details AS
SELECT ...
```

PostgreSQL restricts some changes to output columns when using CREATE OR REPLACE. For incompatible changes, plan a migration and dependent-object impact.

Remove a view:

```sql
DROP VIEW shop.order_line_details;
```

Avoid CASCADE unless you have reviewed all dependent objects.

## 4. Materialized views store results

A materialized view persists the query result:

```sql
CREATE MATERIALIZED VIEW shop.product_sales AS
SELECT product_id, sum(quantity) AS units_sold
FROM shop.order_items
GROUP BY product_id;
```

Read it like a table:

```sql
SELECT * FROM shop.product_sales;
```

It will not automatically reflect later table changes. Refresh it:

```sql
REFRESH MATERIALIZED VIEW shop.product_sales;
```

A refresh recomputes the result. It can consume resources and block some reads depending on method and object state.

## 5. Concurrent refresh

A concurrent refresh can allow reads during refresh:

```sql
REFRESH MATERIALIZED VIEW CONCURRENTLY shop.product_sales;
```

It requires a qualifying unique index that covers all rows and uses only column names (not expressions or a partial predicate). The materialized view must already be populated. Check the current docs for exact requirements and operational effects.

Example index:

```sql
CREATE UNIQUE INDEX product_sales_product_id_uq
ON shop.product_sales (product_id);
```

Use concurrent refresh when availability matters and the extra requirements are satisfied.

## 6. Choosing between a view and a materialized view

Choose a regular view when current data is required and its query cost is acceptable. Choose a materialized view when a costly calculation can tolerate being stale between refreshes.

Document:

- How fresh the data must be.
- Who runs refresh and how often.
- What happens if refresh fails.
- Whether a concurrent refresh is required.
- How the result is monitored.

## Exercises

1. Does a regular view store a separate copy of every output row?
2. Create a view showing product names and prices.
3. What must happen before a materialized view reflects new underlying rows?
4. Why is a view not automatically a security boundary?
5. What unique index requirement applies to CONCURRENTLY refresh?
6. Choose view or materialized view for a report requiring data updated every second.
7. Choose view or materialized view for a large daily report that may be one hour stale.

## Challenges

### Challenge A: Create an order total view

Create a view with one row per order and a total calculated from quantity times unit_price. Consider how orders with no items should appear.

### Challenge B: Materialize monthly totals

Create a materialized view grouping order items by month. State when and how you would refresh it.

### Challenge C: Inspect dependencies

Use PostgreSQL catalog tools or psql help to inspect a view definition and explain what might break if a source column is renamed.

## Answer key

1. No. A regular view stores the query definition and evaluates it when queried.
2. `CREATE VIEW shop.product_prices AS SELECT product_id, product_name, unit_price FROM shop.products;`
3. Refresh it with `REFRESH MATERIALIZED VIEW` (or eligible CONCURRENTLY form).
4. Access depends on grants, ownership, view security options, and policies; merely hiding a table behind a view does not guarantee safe access.
5. A qualifying unique index over all rows, using only column names; the view must be populated.
6. Regular view, if query performance is acceptable, because freshness is important.
7. Materialized view may be appropriate because precomputation helps and the stated staleness is acceptable.
8. **Challenge A:** Start from orders LEFT JOIN order_items, group by order ID, and use `COALESCE(sum(quantity * unit_price), 0)` so orders without items total zero.
9. **Challenge B:** Group by `date_trunc('month', ordered_at)` after joining order items to orders. Refresh on a schedule that meets the one-hour freshness requirement and monitor failures.
10. **Challenge C:** psql `\d+ shop.order_line_details` or the pg_get_viewdef catalog function can show the definition. Renaming/removing a source column can invalidate or alter dependent query behavior, so inspect dependencies and migrate carefully.

## Key takeaways

- Views save a query definition and normally show current data.
- Materialized views store a result and need refreshes.
- CONCURRENTLY refresh has prerequisites.
- A view does not replace correct permission design.
- Freshness and refresh operations are part of the materialized-view design.

## Further reading

- [CREATE VIEW](https://www.postgresql.org/docs/current/sql-createview.html)
- [CREATE MATERIALIZED VIEW](https://www.postgresql.org/docs/current/sql-creatematerializedview.html)
- [REFRESH MATERIALIZED VIEW](https://www.postgresql.org/docs/current/sql-refreshmaterializedview.html)
