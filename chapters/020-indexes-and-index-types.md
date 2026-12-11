# Chapter 020: Indexes and Index Types

## Learning goals

You will understand why indexes speed up some reads, create and inspect common indexes, recognize write/storage costs, and choose indexes based on real query patterns.

## 1. What is an index?

An index is a separate data structure that helps PostgreSQL find table rows without scanning every row. It is similar to a book index: the index adds storage and must be maintained, but it can make lookups much faster.

PostgreSQL can use a sequential scan even when an index exists. The planner chooses a plan based on estimated cost; a sequential scan may be faster for small tables or queries that return many rows.

## 2. Create a B-tree index

B-tree is the default index type and supports equality, range comparisons, and ordered retrieval for many data types:

```sql
CREATE INDEX orders_customer_id_idx
ON shop.orders (customer_id);
```

This can help queries filtering or joining by customer_id:

```sql
SELECT order_id, ordered_at
FROM shop.orders
WHERE customer_id = 1
ORDER BY ordered_at DESC;
```

The index above does not include ordered_at. A composite index may better fit the filter-plus-sort pattern:

```sql
CREATE INDEX orders_customer_date_idx
ON shop.orders (customer_id, ordered_at DESC);
```

Column order matters. A multicolumn B-tree is most effective when queries constrain its leading columns.

## 3. Unique and partial indexes

A unique index prevents duplicate values:

```sql
CREATE UNIQUE INDEX products_name_uq
ON shop.products (product_name);
```

Often a UNIQUE constraint is preferable because it expresses the integrity rule directly; PostgreSQL creates an index to enforce it.

A partial index contains only rows matching a predicate:

```sql
CREATE INDEX active_products_price_idx
ON shop.products (unit_price)
WHERE active = true;
```

The query must have a condition PostgreSQL can recognize as implying the predicate. Partial indexes are useful for stable subsets, but add complexity.

## 4. Expression indexes

An expression index stores a computed expression:

```sql
CREATE INDEX customers_lower_email_idx
ON shop.customers (lower(email));
```

It can help a query using the same expression:

```sql
SELECT customer_id
FROM shop.customers
WHERE lower(email) = lower('ASHA@example.test');
```

A normal index on email may not serve this exact expression query.

## 5. Other index types

- **Hash:** equality comparisons; B-tree is usually the default choice unless a measured need says otherwise.
- **GIN:** composite values such as arrays, JSONB, and full-text search.
- **GiST:** geometric, range, and extensible operator classes.
- **BRIN:** very large tables where values correlate with physical row order, such as append-ordered timestamps.

Each type supports particular operators and workloads. Confirm the operator class and query behavior in current documentation.

## 6. Index costs and maintenance

Indexes consume disk, increase INSERT/UPDATE/DELETE work, and may need maintenance. Too many indexes can slow writes and complicate planning. Do not create an index for every column automatically.

Check whether an index is used with `EXPLAIN` and representative data. A tiny practice table may still use a sequential scan even when an index would help a much larger production table.

Use `CREATE INDEX CONCURRENTLY` for certain production additions when avoiding a long write-blocking build is important. It has operational restrictions: it cannot run inside a transaction block and may leave an invalid index if it fails. Learn the exact procedure before applying it to critical systems.

## 7. Inspect indexes

In psql:

```text
\di shop.*
\d shop.orders
```

In SQL, inspect PostgreSQL catalog views such as `pg_indexes`:

```sql
SELECT indexname, indexdef
FROM pg_indexes
WHERE schemaname = 'shop';
```

## Exercises

1. What trade-off does an index introduce?
2. Which index type is the default and commonly supports equality and range lookups?
3. Why can an index exist but PostgreSQL still choose a sequential scan?
4. What is the leading-column behavior of a multicolumn B-tree?
5. Which index type is commonly used for JSONB containment?
6. Why can too many indexes make writes slower?
7. Create an index on `shop.orders(customer_id)` and inspect it.

## Challenges

### Challenge A: Match a query

Given a frequent query filtering by `customer_id` and sorting by `ordered_at DESC`, propose a composite index. Explain the order of columns.

### Challenge B: Case-insensitive email lookup

Create an expression index on `lower(email)` and write a query that can use the same expression.

### Challenge C: Measure, do not guess

Run EXPLAIN on a query before and after adding an index on a realistic larger dataset. Compare plan and estimated cost. Do not claim speedup based only on a tiny table.

## Answer key

1. Faster reads for some queries versus extra disk space and slower writes/maintenance.
2. B-tree.
3. A sequential scan can be cheaper for small tables or when a large fraction of rows is needed.
4. The index is most useful for conditions on its first column(s); a query on only a later column may not benefit in the same way.
5. GIN is commonly used for JSONB containment/search operators.
6. Every relevant index must be updated as rows change.
7. `CREATE INDEX orders_customer_idx ON shop.orders(customer_id);`; inspect with `\d shop.orders` or pg_indexes.
8. **Challenge A:** `CREATE INDEX orders_customer_ordered_idx ON shop.orders (customer_id, ordered_at DESC);` Filter equality on customer_id uses the leading key, and ordered_at supports the sort within that customer.
9. **Challenge B:** `CREATE INDEX customers_email_lower_idx ON shop.customers (lower(email));`; query with `WHERE lower(email) = lower($1)` in parameterized application SQL.
10. **Challenge C:** Plan choice and timing depend on data distribution, table size, cache, and query shape. Record both plan and repeatable timing; do not infer results from one run.

## Key takeaways

- Indexes speed up some reads at a storage and write cost.
- B-tree is a strong default; GIN/GiST/BRIN serve specialized workloads.
- Column order and exact query expressions matter.
- The planner may choose a sequential scan intentionally.
- Measure with representative data and EXPLAIN.

## Further reading

- [Indexes](https://www.postgresql.org/docs/current/indexes.html)
- [Index Types](https://www.postgresql.org/docs/current/indexes-types.html)
- [Multicolumn Indexes](https://www.postgresql.org/docs/current/indexes-multicolumn.html)
- [CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html)
