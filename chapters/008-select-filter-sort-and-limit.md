# Chapter 008: SELECT, Filter, Sort, and Limit

## Learning goals

You will query table data with `SELECT`, choose columns, filter rows with `WHERE`, sort with `ORDER BY`, and limit the number of returned rows safely.

## 1. Select the columns you need

Start with the practice products:

```sql
SELECT product_name, unit_price
FROM shop.products;
```

This returns only the named columns. Avoid `SELECT *` in application code and long-lived reports: adding a table column can unexpectedly change the output, and fetching unused data wastes resources. `SELECT *` is convenient while exploring.

Use `DISTINCT` to remove duplicate result rows:

```sql
SELECT DISTINCT status
FROM shop.orders;
```

With several selected columns, `DISTINCT` applies to the entire selected row combination.

## 2. Filter rows with WHERE

`WHERE` keeps rows whose condition is true:

```sql
SELECT product_name, unit_price
FROM shop.products
WHERE unit_price < 200;
```

Common filters:

```sql
-- Exact match
SELECT * FROM shop.products WHERE active = true;

-- A range, including both endpoints
SELECT * FROM shop.products WHERE unit_price BETWEEN 100 AND 800;

-- One of several values
SELECT * FROM shop.orders WHERE status IN ('new', 'paid');

-- Text pattern: percent means any sequence of characters
SELECT * FROM shop.products WHERE product_name LIKE '%lamp%';

-- Case-insensitive pattern match in PostgreSQL
SELECT * FROM shop.products WHERE product_name ILIKE '%LAMP%';

-- Missing values
SELECT * FROM shop.customers WHERE email IS NULL;
```

`BETWEEN` includes both endpoints. `LIKE` is case-sensitive in typical use; `ILIKE` is PostgreSQL's case-insensitive variant for locale-aware matching.

## 3. Combine filters

Use `AND`, `OR`, and parentheses:

```sql
SELECT product_name, unit_price
FROM shop.products
WHERE active = true
  AND (unit_price < 100 OR product_name ILIKE '%lamp%');
```

Parentheses prevent ambiguity and make business rules easier to review. Be especially careful with conditions involving nullable columns.

## 4. Sort rows with ORDER BY

Without `ORDER BY`, row order is not guaranteed. If you need a predictable order, specify one:

```sql
SELECT product_name, unit_price
FROM shop.products
ORDER BY unit_price ASC, product_name ASC;
```

- `ASC` means ascending and is the default.
- `DESC` means descending.
- The second key breaks ties in the first key.

For example, to see the newest orders first:

```sql
SELECT order_id, customer_id, ordered_at
FROM shop.orders
ORDER BY ordered_at DESC, order_id DESC;
```

The unique ID tie-breaker makes the order stable when timestamps match.

NULL values have a sort position; PostgreSQL supports `NULLS FIRST` and `NULLS LAST` to make it explicit:

```sql
ORDER BY due_on ASC NULLS LAST
```

## 5. Limit the output

`LIMIT` returns at most a specified number of rows:

```sql
SELECT product_name, unit_price
FROM shop.products
ORDER BY unit_price DESC, product_id
LIMIT 5;
```

Use `OFFSET` to skip rows:

```sql
SELECT product_id, product_name
FROM shop.products
ORDER BY product_id
LIMIT 10 OFFSET 20;
```

This is basic pagination. For large or frequently changing datasets, keyset pagination using a stable key can be more efficient and consistent than a large OFFSET.

Always combine LIMIT with ORDER BY when the identity of the returned rows matters. Without ordering, the chosen rows are unpredictable.

## 6. A practical shop query

Find the five most expensive active products:

```sql
SELECT product_id, product_name, unit_price
FROM shop.products
WHERE active = true
ORDER BY unit_price DESC, product_id
LIMIT 5;
```

Read it from the source outward: choose columns, read products, keep active rows, sort by price and ID, return five.

## 7. Filtering NULL correctly

To find rows where a nullable column has no value:

```sql
WHERE some_column IS NULL
```

To find rows with any value:

```sql
WHERE some_column IS NOT NULL
```

Do not use `= NULL`, `<> NULL`, or `NOT (column = NULL)`. These conditions evaluate to unknown.

## Exercises

1. Select only `product_name` from `shop.products`.
2. Find products priced at least 100 and at most 500.
3. Find orders whose status is either `new` or `paid`.
4. Sort products from most expensive to least expensive. Add a tie-breaker.
5. Return the three newest orders with deterministic ordering.
6. What is the risk of using LIMIT without ORDER BY?
7. Find customers with a missing email using the correct NULL predicate.

## Challenges

### Challenge A: Product search

Write a query that finds active products whose name contains `pen` regardless of letter case, sorts cheapest first, and returns at most 10.

### Challenge B: Page through IDs

Return products 11–20 by `product_id`. Make the order deterministic.

### Challenge C: Translate a sentence

Translate this requirement into SQL: “Show the 5 lowest-priced active products costing more than 0, with ties ordered by product ID.”

## Answer key

1. `SELECT product_name FROM shop.products;`
2. `SELECT * FROM shop.products WHERE unit_price BETWEEN 100 AND 500;`
3. `SELECT * FROM shop.orders WHERE status IN ('new', 'paid');`
4. `SELECT product_name, unit_price FROM shop.products ORDER BY unit_price DESC, product_id ASC;`
5. `SELECT order_id, ordered_at FROM shop.orders ORDER BY ordered_at DESC, order_id DESC LIMIT 3;`
6. The database is free to return any qualifying rows because result order is not guaranteed.
7. `SELECT * FROM shop.customers WHERE email IS NULL;`
8. **Challenge A:** `SELECT product_id, product_name, unit_price FROM shop.products WHERE active = true AND product_name ILIKE '%pen%' ORDER BY unit_price, product_id LIMIT 10;`
9. **Challenge B:** `SELECT product_id, product_name FROM shop.products ORDER BY product_id LIMIT 10 OFFSET 10;`
10. **Challenge C:** `SELECT product_id, product_name, unit_price FROM shop.products WHERE active = true AND unit_price > 0 ORDER BY unit_price ASC, product_id ASC LIMIT 5;`

## Key takeaways

- Select only the columns you need.
- WHERE filters rows; use parentheses for mixed conditions.
- ORDER BY is required for predictable order.
- LIMIT without ORDER BY does not guarantee which rows are returned.
- Use `IS NULL` and `IS NOT NULL` for missing values.

## Further reading

- [SELECT](https://www.postgresql.org/docs/current/sql-select.html)
- [Sorting Rows](https://www.postgresql.org/docs/current/queries-order.html)
- [Pattern Matching](https://www.postgresql.org/docs/current/functions-matching.html)
- [LIMIT and OFFSET](https://www.postgresql.org/docs/current/queries-limit.html)
