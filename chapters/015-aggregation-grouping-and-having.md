# Chapter 015: Aggregation, GROUP BY, and HAVING

## Learning goals

You will summarize many rows with aggregate functions, group rows, filter groups with HAVING, and avoid common mistakes involving NULLs and duplicate joins.

## 1. Aggregate functions

An aggregate function consumes multiple input rows and returns one result:

```sql
SELECT count(*) AS product_count,
       min(unit_price) AS lowest_price,
       max(unit_price) AS highest_price,
       avg(unit_price) AS average_price,
       sum(unit_price) AS sum_of_prices
FROM shop.products;
```

Common aggregates:

- `count(*)`: counts rows.
- `count(expression)`: counts non-NULL values in the expression.
- `sum`, `avg`, `min`, `max`: summarize values.

If no rows match, `count` returns zero. Most other aggregates return NULL for no input rows.

## 2. GROUP BY

`GROUP BY` creates one group for each distinct grouping value:

```sql
SELECT status, count(*) AS order_count
FROM shop.orders
GROUP BY status
ORDER BY status;
```

Every selected expression must either be grouped, aggregated, or be functionally dependent on a grouped key in a way PostgreSQL recognizes.

Group by more than one column to create finer groups:

```sql
SELECT customer_id, status, count(*) AS order_count
FROM shop.orders
GROUP BY customer_id, status
ORDER BY customer_id, status;
```

NULL values form a group of their own.

## 3. WHERE and HAVING

- `WHERE` filters input rows before grouping.
- `HAVING` filters completed groups after aggregation.

Find customers with at least two orders:

```sql
SELECT customer_id, count(*) AS order_count
FROM shop.orders
GROUP BY customer_id
HAVING count(*) >= 2;
```

Filter to recent orders before grouping:

```sql
SELECT customer_id, count(*) AS recent_order_count
FROM shop.orders
WHERE ordered_at >= current_date - interval '30 days'
GROUP BY customer_id
HAVING count(*) >= 1;
```

Filtering early can reduce work and expresses the intended input set clearly.

## 4. Aggregation over joins

Calculate customer order counts, including customers with zero orders:

```sql
SELECT c.customer_id, c.full_name, count(o.order_id) AS order_count
FROM shop.customers AS c
LEFT JOIN shop.orders AS o ON o.customer_id = c.customer_id
GROUP BY c.customer_id, c.full_name
ORDER BY c.full_name;
```

Use `count(o.order_id)`, not `count(*)`, for a LEFT JOIN if you want zero for customers with no matching order. The preserved customer row still exists, so `count(*)` would count it.

Join multiplication can inflate totals. If you join one order to multiple item rows, counting orders may count each order more than once. Use `count(DISTINCT o.order_id)` when appropriate, or aggregate at the correct level before joining.

## 5. Conditional aggregation

Use FILTER to calculate multiple conditional totals:

```sql
SELECT
  count(*) AS all_orders,
  count(*) FILTER (WHERE status = 'paid') AS paid_orders,
  count(*) FILTER (WHERE status = 'new') AS new_orders
FROM shop.orders;
```

A portable alternative is `sum(CASE WHEN ... THEN 1 ELSE 0 END)`, though PostgreSQL FILTER is clear and concise.

## 6. NULL behavior in aggregates

Most aggregates ignore NULL inputs. For example, `avg(score)` averages known scores; it does not treat missing values as zero. `count(score)` excludes NULL rows, while `count(*)` counts all rows.

Do not replace NULL with zero unless zero is the correct business meaning. Use `COALESCE` only when the presentation or calculation rule calls for it.

## Exercises

1. Count all products.
2. Calculate average product price.
3. Count orders by status.
4. Show customer IDs with at least three orders.
5. Why does `count(o.order_id)` return zero for a customer with no orders after a LEFT JOIN?
6. What is the difference between WHERE and HAVING?
7. Why might a join cause `sum(order_total)` to be counted multiple times?

## Challenges

### Challenge A: Order items by product

For each product, calculate total units ordered and number of order lines. Include only products with at least one order line.

### Challenge B: Customer order report

Return every customer with an order count, including zero-order customers, then sort highest count first and name second.

### Challenge C: Conditional counts

Return a single row with total orders and counts for each status, using FILTER.

## Answer key

1. `SELECT count(*) FROM shop.products;`
2. `SELECT avg(unit_price) FROM shop.products;`
3. `SELECT status, count(*) FROM shop.orders GROUP BY status ORDER BY status;`
4. `SELECT customer_id, count(*) FROM shop.orders GROUP BY customer_id HAVING count(*) >= 3;`
5. The unmatched right-side order_id is NULL, and count(expression) ignores NULL values.
6. WHERE filters rows before groups are built; HAVING filters groups after aggregate values are calculated.
7. If an order joins to several item rows, the order total repeats once per item; aggregate first or count distinct order IDs.
8. **Challenge A:** Join products to order_items, group by product ID/name, compute `sum(quantity)` and `count(*)`. An INNER JOIN naturally excludes unsold products.
9. **Challenge B:** LEFT JOIN customers to orders; group by customer key and name; use `count(o.order_id)`; order by count DESC, name.
10. **Challenge C:** `SELECT count(*) AS total, count(*) FILTER (WHERE status = 'new') AS new_count, count(*) FILTER (WHERE status = 'paid') AS paid_count FROM shop.orders;`

## Key takeaways

- Aggregates summarize sets of rows.
- GROUP BY defines groups; HAVING filters those groups.
- WHERE filters input rows before aggregation.
- In outer joins, count a nullable right-side key for zero-match groups.
- Check for row multiplication before trusting aggregate totals.

## Further reading

- [Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
- [GROUP BY and HAVING](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-GROUP)
- [SELECT](https://www.postgresql.org/docs/current/sql-select.html)
