# Chapter 006: SQL Basics and Expressions

## Learning goals

You will learn the shape of a SQL statement, how to write expressions, use aliases and comments, combine conditions, and distinguish SQL keywords from identifiers and values.

## 1. A query is a request

A SQL statement tells PostgreSQL what result or change you want. SQL is declarative: you describe the desired result, while the database chooses how to produce it.

A simple read query:

```sql
SELECT product_name, unit_price
FROM shop.products;
```

- `SELECT` chooses the output expressions.
- `FROM` identifies the source table.
- A semicolon ends the statement in clients such as psql.

A query can use multiple lines for readability. SQL keywords are commonly uppercase, but PostgreSQL accepts lowercase keywords too.

## 2. Expressions and aliases

An **expression** produces a value. It can be a literal, column, function, operator, or combination:

```sql
SELECT
  2 + 3 AS sum,
  10 / 2 AS half,
  upper('postgres') AS uppercase_text;
```

Aliases label result columns:

```sql
SELECT
  product_name AS item,
  unit_price AS price
FROM shop.products;
```

Use `AS` for clarity. PostgreSQL permits omitting it, but explicit aliases are easier for beginners to read. An alias can be used in `ORDER BY`, but generally not in another expression in the same SELECT list; use a subquery or repeat the expression when needed.

## 3. Operators and precedence

Arithmetic operators include `+`, `-`, `*`, `/`, and `%` (remainder). Parentheses make intended order obvious:

```sql
SELECT 2 + 3 * 4 AS without_parentheses;   -- 14
SELECT (2 + 3) * 4 AS with_parentheses;    -- 20
```

Text can be concatenated with `||`:

```sql
SELECT 'Hello, ' || 'PostgreSQL' AS greeting;
```

Comparison operators include `=`, `<>` (not equal), `<`, `<=`, `>`, and `>=`.

```sql
SELECT 5 >= 3 AS is_true;
```

The result is a Boolean: `true` or `false`.

## 4. Logical conditions

Use `AND`, `OR`, and `NOT` to combine Boolean conditions:

```sql
SELECT product_name, unit_price
FROM shop.products
WHERE active = true
  AND unit_price < 500;
```

Parenthesize mixed `AND` and `OR` conditions to make intent explicit:

```sql
SELECT product_name
FROM shop.products
WHERE active = true
  AND (unit_price < 100 OR product_name = 'Desk lamp');
```

SQL uses three-valued logic: a comparison involving `NULL` is usually unknown, not true or false. Therefore, `column = NULL` does not test for missing data. Use `IS NULL` or `IS NOT NULL`; Chapter 007 covers this carefully.

## 5. Comments and formatting

Single-line comments begin with `--`. Block comments use `/* ... */`:

```sql
-- Show products that cost less than 100.
SELECT product_name, unit_price
FROM shop.products
WHERE unit_price < 100;

/* A block comment can cover
   more than one line. */
SELECT count(*) FROM shop.products;
```

Comments should explain why something is done, not repeat the syntax in English.

Readable formatting matters. Put major clauses on separate lines, indent conditions, and include spaces around operators.

## 6. Values are not identifiers

A **column identifier** names a database object; a **value** is data. Do not build SQL by joining user input into a string. In application code, use parameterized queries, for example:

```sql
SELECT product_name
FROM shop.products
WHERE product_id = $1;
```

Here `$1` is a positional parameter placeholder used by PostgreSQL prepared statements and many drivers. Your driver supplies the value separately. Do not put quotes around the placeholder.

## 7. A query pipeline preview

A SELECT query often appears in this order:

```sql
SELECT ...
FROM ...
WHERE ...
GROUP BY ...
HAVING ...
ORDER BY ...
LIMIT ...;
```

The written order is not the same as every internal evaluation detail. For learning, think of it as choosing rows from a source, filtering them, optionally grouping them, selecting output, and ordering or limiting the result. Later chapters explain filtering and grouping more fully.

## Exercises

1. Write a query that returns `product_name` and `unit_price` from `shop.products`.
2. What result does `SELECT 8 / 3 AS value;` return for integer operands?
3. Rewrite `SELECT (6 + 4) * 2 AS answer;` without parentheses. What changes?
4. Write a Boolean expression that is true when 12 is between 10 and 20 using comparisons and `AND`.
5. What does `||` do for text values?
6. Why should user-provided input be bound as a parameter instead of concatenated into SQL?
7. Explain the difference between an identifier and a value.

## Challenges

### Challenge A: Receipt expression

Write a query over `shop.order_items` that returns `order_id`, `product_id`, `quantity`, `unit_price`, and a calculated `line_total`.

### Challenge B: Logical condition

Select active products that either cost less than 100 or cost at least 500. Use parentheses so the intended logic is clear.

### Challenge C: Make the query readable

Take a one-line query and reformat it with clauses on separate lines and a short explanatory comment.

## Answer key

1. `SELECT product_name, unit_price FROM shop.products;`
2. Integer division returns `2` because the fractional part is discarded when both operands are integers. Use a numeric operand such as `8::numeric / 3` for a decimal result.
3. `SELECT 6 + 4 * 2 AS answer;` returns 14, while the parenthesized version returns 20. Parentheses change the order.
4. `SELECT 12 >= 10 AND 12 <= 20 AS in_range;` returns true.
5. It concatenates text, for example `'a' || 'b'` returns `ab`.
6. Parameterization keeps data separate from SQL syntax, helps prevent SQL injection, and lets the driver handle types correctly.
7. An identifier names an object such as a table or column; a value is data stored in or compared against that object.
8. **Challenge A:** `SELECT order_id, product_id, quantity, unit_price, quantity * unit_price AS line_total FROM shop.order_items;`
9. **Challenge B:** `SELECT product_name FROM shop.products WHERE active = true AND (unit_price < 100 OR unit_price >= 500);`
10. **Challenge C:** Any correctly formatted equivalent query is valid; the comment should add context rather than merely restate a clause.

## Key takeaways

- SQL describes the result you want.
- Expressions combine literals, columns, operators, and functions.
- Use parentheses to make mixed logic and arithmetic clear.
- SQL treats NULL with three-valued logic; do not compare it with `=`.
- Parameterize application inputs instead of building query strings.

## Further reading

- [SQL Syntax](https://www.postgresql.org/docs/current/sql-syntax.html)
- [Operators and Operator Precedence](https://www.postgresql.org/docs/current/sql-syntax-lexical.html#SQL-PRECEDENCE)
- [Value Expressions](https://www.postgresql.org/docs/current/sql-expressions.html)
- [Prepared Statements](https://www.postgresql.org/docs/current/sql-prepare.html)
