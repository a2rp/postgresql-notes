# Chapter 014: Joins and Relationships

## Learning goals

You will combine related rows with INNER, LEFT, RIGHT, and FULL joins, understand join conditions, avoid accidental row multiplication, and join the shop practice tables.

## 1. Why joins exist

Relational data is split into tables to reduce duplication. A join brings related data together for a query. The relationship is usually expressed with a primary-key/foreign-key pair.

Show order headers with the customer name:

```sql
SELECT o.order_id, o.ordered_at, c.full_name
FROM shop.orders AS o
JOIN shop.customers AS c
  ON c.customer_id = o.customer_id;
```

Aliases such as `o` and `c` make long queries shorter. Always qualify a column when more than one table has a column with the same name.

## 2. INNER JOIN

`JOIN` means `INNER JOIN`. It returns only rows with a match on both sides:

```sql
SELECT c.customer_id, c.full_name, o.order_id
FROM shop.customers AS c
INNER JOIN shop.orders AS o
  ON o.customer_id = c.customer_id;
```

A customer with no orders is absent from this result.

The ON expression defines which rows match. Omitting or weakening the join condition can create a Cartesian product: every left row paired with every right row. That may produce a huge and incorrect result.

## 3. LEFT JOIN

A LEFT JOIN keeps every row from the left side and adds matching right-side values. If there is no match, right-side columns become NULL:

```sql
SELECT c.customer_id, c.full_name, o.order_id
FROM shop.customers AS c
LEFT JOIN shop.orders AS o
  ON o.customer_id = c.customer_id
ORDER BY c.customer_id, o.order_id;
```

Find customers who have no orders:

```sql
SELECT c.customer_id, c.full_name
FROM shop.customers AS c
LEFT JOIN shop.orders AS o
  ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL;
```

An alternative uses `NOT EXISTS`, often clear for an anti-match:

```sql
SELECT c.customer_id, c.full_name
FROM shop.customers AS c
WHERE NOT EXISTS (
  SELECT 1
  FROM shop.orders AS o
  WHERE o.customer_id = c.customer_id
);
```

## 4. RIGHT and FULL joins

A RIGHT JOIN preserves all rows from the right table. It can usually be rewritten as a LEFT JOIN by swapping table order, which many teams find easier to read.

A FULL OUTER JOIN preserves unmatched rows from both sides:

```sql
SELECT c.customer_id, c.full_name, o.order_id
FROM shop.customers AS c
FULL OUTER JOIN shop.orders AS o
  ON o.customer_id = c.customer_id;
```

Use it when unmatched records on both sides are meaningful, such as comparing two imported datasets.

## 5. Join multiple tables

Order line report:

```sql
SELECT
  o.order_id,
  c.full_name AS customer,
  p.product_name,
  oi.quantity,
  oi.unit_price,
  oi.quantity * oi.unit_price AS line_total
FROM shop.orders AS o
JOIN shop.customers AS c ON c.customer_id = o.customer_id
JOIN shop.order_items AS oi ON oi.order_id = o.order_id
JOIN shop.products AS p ON p.product_id = oi.product_id
ORDER BY o.order_id, p.product_name;
```

Each join follows a relationship. Reading the ON clauses is essential: the database does not infer that two columns should be connected just because their names look similar.

## 6. Outer join filter placement

A condition on the right-side table in WHERE can turn a LEFT JOIN into behavior similar to an inner join:

```sql
-- Customers without a matching active order disappear:
SELECT c.customer_id, o.order_id
FROM shop.customers AS c
LEFT JOIN shop.orders AS o
  ON o.customer_id = c.customer_id
WHERE o.status = 'paid';
```

If the intent is to keep every customer but only match paid orders, put the filter in ON:

```sql
SELECT c.customer_id, o.order_id
FROM shop.customers AS c
LEFT JOIN shop.orders AS o
  ON o.customer_id = c.customer_id
 AND o.status = 'paid';
```

This distinction is important for outer joins.

## 7. Many-to-many joins

A learner can take many courses, and each course can have many learners. The join table connects them:

```sql
SELECT l.full_name, c.course_name, e.enrolled_on
FROM practice.enrollments AS e
JOIN practice.learners AS l ON l.learner_id = e.learner_id
JOIN practice.courses AS c ON c.course_id = e.course_id;
```

The link table is not merely an implementation detail; it can hold facts about the relationship.

## Exercises

1. Which join returns only matching rows?
2. Which join keeps all rows from the left table?
3. Write a query to show every customer and any order they placed, including customers without orders.
4. Find products that have never appeared in an order.
5. Why can missing an ON condition return an unexpectedly large result?
6. In a LEFT JOIN, how can a WHERE filter on the right table remove left-side rows?
7. What table connects the many-to-many relationship between orders and products?

## Challenges

### Challenge A: Customer order summary rows

Return each customer name and order ID, preserving customers who have no orders. Sort by name and order ID.

### Challenge B: Unsold products

Use `NOT EXISTS` to find active products that have no row in `shop.order_items`.

### Challenge C: Diagnose row multiplication

Join customers directly to order_items using customer_id even though order_items has no such column. Explain the correct join path and why each ON condition matters.

## Answer key

1. INNER JOIN.
2. LEFT JOIN.
3. `SELECT c.full_name, o.order_id FROM shop.customers AS c LEFT JOIN shop.orders AS o ON o.customer_id = c.customer_id ORDER BY c.full_name, o.order_id;`
4. `SELECT p.product_id, p.product_name FROM shop.products AS p WHERE NOT EXISTS (SELECT 1 FROM shop.order_items AS oi WHERE oi.product_id = p.product_id);`
5. Without a match rule, each row on one side may pair with every row on the other, creating a Cartesian product.
6. Rows with no match have NULL right-side values; a WHERE predicate such as `o.status = 'paid'` evaluates to unknown and removes them. Put the optional-side condition in ON if unmatched left rows must remain.
7. `shop.order_items`.
8. **Challenge A:** Query from customers LEFT JOIN orders and order by the requested columns.
9. **Challenge B:** Use the query in exercise 4 with `p.active = true`.
10. **Challenge C:** Join customers to orders by customer_id, then orders to order_items by order_id. Each condition maps the matching key; skipping a relationship can pair unrelated data or multiply rows.

## Key takeaways

- Joins combine rows using explicit match conditions.
- INNER keeps matches; LEFT preserves every left row.
- Filters in WHERE and ON behave differently for outer joins.
- Use NOT EXISTS for clear anti-match queries.
- Verify row counts and join paths when results multiply unexpectedly.

## Further reading

- [Table Expressions and Joins](https://www.postgresql.org/docs/current/queries-table-expressions.html)
- [Qualified Names](https://www.postgresql.org/docs/current/ddl-schemas.html#DDL-SCHEMAS-PATH)
- [Subquery Expressions](https://www.postgresql.org/docs/current/functions-subquery.html)
