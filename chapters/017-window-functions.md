# Chapter 017: Window Functions

## Learning goals

You will calculate values across related rows without collapsing them, use PARTITION BY and ORDER BY, rank rows, compute running totals, and distinguish window functions from aggregates.

## 1. What a window function does

An aggregate with GROUP BY returns one row per group. A window function returns a value for each input row while looking across a related set of rows called a **window**.

```sql
SELECT order_id, customer_id, ordered_at,
       count(*) OVER (PARTITION BY customer_id) AS customer_order_count
FROM shop.orders
ORDER BY customer_id, ordered_at;
```

Each order row remains present, and each gets its customer's order count.

The `OVER (...)` clause defines the window. `PARTITION BY` divides rows into groups; without it, the entire result is one partition.

## 2. Ranking rows

```sql
SELECT product_name, unit_price,
       row_number() OVER (ORDER BY unit_price DESC) AS position,
       rank() OVER (ORDER BY unit_price DESC) AS price_rank,
       dense_rank() OVER (ORDER BY unit_price DESC) AS dense_price_rank
FROM shop.products;
```

- `row_number()` gives every row a unique sequence.
- `rank()` leaves gaps after ties.
- `dense_rank()` does not leave gaps.
- Add a unique tie-breaker to make row_number order deterministic.

Rank within categories:

```sql
SELECT customer_id, order_id, ordered_at,
       row_number() OVER (
         PARTITION BY customer_id
         ORDER BY ordered_at DESC, order_id DESC
       ) AS newest_order_number
FROM shop.orders;
```

## 3. Running totals and frames

A running total uses an ordered window:

```sql
SELECT order_id, ordered_at,
       sum(order_id) OVER (
         ORDER BY ordered_at, order_id
         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_sum_example
FROM shop.orders;
```

The frame defines which rows around the current row are included. With ORDER BY, the default frame can include peers with equal ordering values. Use an explicit frame when row-by-row behavior matters.

## 4. LAG and LEAD

`lag` looks at a preceding row; `lead` looks at a following row:

```sql
SELECT order_id, customer_id, ordered_at,
       lag(ordered_at) OVER (
         PARTITION BY customer_id
         ORDER BY ordered_at, order_id
       ) AS previous_order_at
FROM shop.orders;
```

Use these to compare neighboring events, such as the time between consecutive orders.

## 5. Window functions and query order

Window functions are evaluated after WHERE, grouping, and HAVING, so they cannot usually be referenced directly in WHERE at the same query level. Use a subquery or CTE:

```sql
WITH ranked AS (
  SELECT product_id, product_name, unit_price,
         row_number() OVER (ORDER BY unit_price DESC, product_id) AS rn
  FROM shop.products
)
SELECT *
FROM ranked
WHERE rn <= 3;
```

This returns the three highest-priced products.

## 6. Multiple windows

You can define more than one window:

```sql
SELECT order_id, customer_id, ordered_at,
       count(*) OVER (PARTITION BY customer_id) AS customer_count,
       row_number() OVER (PARTITION BY customer_id ORDER BY ordered_at) AS sequence
FROM shop.orders;
```

For readability, PostgreSQL also supports named WINDOW definitions for repeated specifications.

## Exercises

1. How is a window function different from GROUP BY aggregation?
2. Rank products by descending price using rank().
3. What is the difference between rank() and dense_rank() after a tie?
4. Use row_number() to number orders within each customer by newest first.
5. What does PARTITION BY do?
6. Why might you specify a window frame explicitly?
7. Why can a window result require a CTE before filtering?

## Challenges

### Challenge A: Top order per customer

Use row_number() in a CTE and return the newest order for each customer.

### Challenge B: Compare each price to the overall average

Return each product and its price alongside the average price across all products, using a window function. Explain why every row remains visible.

### Challenge C: Product price sequence

Return products ordered by price, with a row number, rank, and dense rank. Include product_id as a tie-breaker for row_number.

## Answer key

1. GROUP BY collapses each group into a row; a window function keeps the input rows and adds a per-row calculation.
2. `SELECT product_name, rank() OVER (ORDER BY unit_price DESC) FROM shop.products;`
3. rank() leaves a gap (1, 1, 3); dense_rank() does not (1, 1, 2).
4. `row_number() OVER (PARTITION BY customer_id ORDER BY ordered_at DESC, order_id DESC)`.
5. It splits rows into independent groups for the window calculation.
6. To make peer and current-row behavior explicit, especially for running totals.
7. Window functions are calculated after WHERE at the same query level; wrap the calculation in a subquery/CTE and filter outside.
8. **Challenge A:** CTE computes `row_number() OVER (PARTITION BY customer_id ORDER BY ordered_at DESC, order_id DESC)`; outer query filters `rn = 1`.
9. **Challenge B:** `SELECT product_name, unit_price, avg(unit_price) OVER () AS average_price FROM shop.products;` With no PARTITION BY, all rows belong to one window, and the window function adds the overall average without collapsing product rows.
10. **Challenge C:** Select all three ranking functions over `ORDER BY unit_price DESC`; row_number uses `ORDER BY unit_price DESC, product_id`.

## Key takeaways

- Window functions preserve rows while adding calculations over related rows.
- PARTITION BY controls groups; ORDER BY controls sequence.
- Use deterministic tie-breakers.
- Use explicit frames for running calculations where peer behavior matters.
- Filter window results from an outer query.

## Further reading

- [Window Functions](https://www.postgresql.org/docs/current/functions-window.html)
- [Window Function Calls](https://www.postgresql.org/docs/current/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS)
