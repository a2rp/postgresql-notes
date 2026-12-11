# Chapter 016: Subqueries, CTEs, and Set Operations

## Learning goals

You will place one query inside another, use EXISTS for related-row tests, organize complex SQL with common table expressions (CTEs), and combine compatible results with set operators.

## 1. Scalar subqueries

A scalar subquery returns one value:

```sql
SELECT product_name, unit_price
FROM shop.products
WHERE unit_price > (
  SELECT avg(unit_price)
  FROM shop.products
);
```

The inner query calculates one average; the outer query compares every product with it. If a scalar subquery returns more than one row, PostgreSQL raises an error.

## 2. IN and NOT IN

Use `IN` when a value should match one from a list or query:

```sql
SELECT order_id, customer_id
FROM shop.orders
WHERE customer_id IN (
  SELECT customer_id
  FROM shop.customers
  WHERE email LIKE '%example.test'
);
```

Be careful with `NOT IN` when the subquery can return NULL: SQL's three-valued logic may make the result unknown. `NOT EXISTS` is often safer for anti-joins.

## 3. EXISTS and correlated subqueries

`EXISTS` asks whether at least one matching row exists:

```sql
SELECT c.customer_id, c.full_name
FROM shop.customers AS c
WHERE EXISTS (
  SELECT 1
  FROM shop.orders AS o
  WHERE o.customer_id = c.customer_id
);
```

The subquery refers to the current outer row's `c.customer_id`, so it is correlated. `NOT EXISTS` finds customers with no orders. PostgreSQL can optimize EXISTS; do not assume a subquery is automatically slow.

## 4. Common table expressions

A CTE is a named query available to the statement that follows it:

```sql
WITH customer_totals AS (
  SELECT customer_id, count(*) AS order_count
  FROM shop.orders
  GROUP BY customer_id
)
SELECT c.full_name, COALESCE(t.order_count, 0) AS order_count
FROM shop.customers AS c
LEFT JOIN customer_totals AS t
  ON t.customer_id = c.customer_id
ORDER BY order_count DESC, c.full_name;
```

CTEs make multi-stage queries easier to read. PostgreSQL may inline or materialize a CTE depending on version, query form, and hints such as MATERIALIZED / NOT MATERIALIZED. Measure performance rather than assuming every CTE creates a temporary table.

A recursive CTE can walk hierarchical data; that topic appears later in the course.

## 5. UNION, INTERSECT, and EXCEPT

Set operations combine compatible query results:

- `UNION`: rows from either query, eliminating duplicates.
- `UNION ALL`: rows from both queries, preserving duplicates.
- `INTERSECT`: rows present in both.
- `EXCEPT`: rows in the first query but not the second.

Both sides need the same number of columns with compatible types:

```sql
SELECT email FROM shop.customers
UNION
SELECT 'support@example.test'::text;
```

Use `UNION ALL` when duplicates are meaningful or already impossible; it avoids duplicate elimination work.

## 6. Ordering set results

Put ORDER BY at the end of the combined query:

```sql
SELECT product_name AS label FROM shop.products
UNION
SELECT status AS label FROM shop.orders
ORDER BY label;
```

The output names come from the first SELECT. Parentheses may be needed when applying ORDER BY or LIMIT to each individual branch.

## 7. Choose the clearest form

A join, EXISTS, or subquery can sometimes express similar logic. Pick the form that makes the intended relationship clear, then inspect EXPLAIN for large workloads.

- Need columns from both tables? Use a JOIN.
- Need only to test whether related rows exist? EXISTS can express that directly.
- Need a value from a one-row calculation? Use a scalar subquery.
- Need named stages? Use a CTE.

## Exercises

1. Find products priced above the average product price.
2. Use EXISTS to find customers who have at least one order.
3. Why can NOT IN behave unexpectedly with NULL?
4. What does UNION do to duplicates? What does UNION ALL do?
5. What must match between the two branches of a UNION?
6. Write a CTE that counts orders by customer.
7. When is EXISTS clearer than a JOIN?

## Challenges

### Challenge A: Customers with no orders

Write a NOT EXISTS query that returns names of customers with no orders.

### Challenge B: Compare product groups

Combine product names and order statuses into one labeled result column, remove duplicates, and sort the output.

### Challenge C: Average comparison with a CTE

Write a CTE for average product price and select products more expensive than that value.

## Answer key

1. `SELECT product_name, unit_price FROM shop.products WHERE unit_price > (SELECT avg(unit_price) FROM shop.products);`
2. Use `WHERE EXISTS (SELECT 1 FROM shop.orders o WHERE o.customer_id = c.customer_id)`.
3. A NULL in the subquery can make `NOT IN` evaluate to unknown rather than true; NOT EXISTS avoids that trap.
4. UNION removes duplicates; UNION ALL preserves them.
5. Same number of output columns, with compatible corresponding data types.
6. `WITH totals AS (SELECT customer_id, count(*) AS n FROM shop.orders GROUP BY customer_id) SELECT * FROM totals;`
7. When the question is only whether a matching row exists, and columns from the matched table are not needed.
8. **Challenge A:** `SELECT c.full_name FROM shop.customers c WHERE NOT EXISTS (SELECT 1 FROM shop.orders o WHERE o.customer_id = c.customer_id);`
9. **Challenge B:** `SELECT product_name AS label FROM shop.products UNION SELECT status AS label FROM shop.orders ORDER BY label;`
10. **Challenge C:** `WITH avg_price AS (SELECT avg(unit_price) AS value FROM shop.products) SELECT p.product_name, p.unit_price FROM shop.products p CROSS JOIN avg_price a WHERE p.unit_price > a.value;`

## Key takeaways

- Subqueries can return values, sets, or existence checks.
- EXISTS is useful for related-row tests.
- CTEs give complex queries readable named stages.
- UNION removes duplicates; UNION ALL does not.
- Watch for NULL behavior with NOT IN.

## Further reading

- [Subquery Expressions](https://www.postgresql.org/docs/current/functions-subquery.html)
- [WITH Queries](https://www.postgresql.org/docs/current/queries-with.html)
- [Combining Queries](https://www.postgresql.org/docs/current/queries-union.html)
