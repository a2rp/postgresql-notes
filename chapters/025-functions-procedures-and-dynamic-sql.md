# Chapter 025: Functions, Procedures, and Dynamic SQL

## Learning goals

You will write reusable SQL and PL/pgSQL functions, understand the difference between functions and procedures, return rows, and construct dynamic SQL safely.

## 1. SQL functions

A function can package a calculation:

```sql
CREATE OR REPLACE FUNCTION practice.add_tax(amount numeric, rate numeric)
RETURNS numeric
LANGUAGE sql
IMMUTABLE
AS $$
  SELECT amount * (1 + rate);
$$;

SELECT practice.add_tax(100, 0.18);
```

The result is 118.00. Volatility labels matter:

- `IMMUTABLE`: same inputs always produce the same result.
- `STABLE`: same result within a statement/transaction context, but may depend on configuration or database state.
- `VOLATILE`: may change on each call or have side effects.

Only mark a function as immutable when it truly is. Incorrect volatility declarations can produce wrong results in indexes and query optimization.

## 2. PL/pgSQL function

```sql
CREATE OR REPLACE FUNCTION practice.product_count()
RETURNS bigint
LANGUAGE plpgsql
AS $$
DECLARE
  result_count bigint;
BEGIN
  SELECT count(*) INTO result_count
  FROM shop.products;

  RETURN result_count;
END;
$$;

SELECT practice.product_count();
```

A function returns a value and can be used in SQL expressions, subject to its behavior and volatility.

## 3. Return a set of rows

Use `RETURNS TABLE` for a table-shaped result:

```sql
CREATE OR REPLACE FUNCTION shop.active_products()
RETURNS TABLE (product_id integer, product_name text, unit_price numeric)
LANGUAGE sql
STABLE
AS $$
  SELECT p.product_id, p.product_name, p.unit_price
  FROM shop.products AS p
  WHERE p.active = true;
$$;

SELECT * FROM shop.active_products();
```

When choosing declared return types, match the table column types. You can also use `SETOF some_table` when returning that table's row type.

## 4. Procedures

A procedure is invoked with `CALL` and does not return a function value:

```sql
CREATE OR REPLACE PROCEDURE practice.mark_order_paid(target_order_id integer)
LANGUAGE plpgsql
AS $$
BEGIN
  UPDATE shop.orders
  SET status = 'paid'
  WHERE order_id = target_order_id;
END;
$$;

CALL practice.mark_order_paid(1);
```

Functions and procedures have different call and transaction semantics. A procedure can perform transaction control in permitted contexts, but transaction control is restricted when CALL is nested in a transaction block and in other situations. Confirm the current documentation before relying on it.

## 5. Parameters and defaults

Function parameters can have defaults, but required parameters must precede parameters with defaults:

```sql
CREATE OR REPLACE FUNCTION practice.greet(person_name text DEFAULT 'friend')
RETURNS text
LANGUAGE sql
IMMUTABLE
AS $$ SELECT 'Hello, ' || person_name || '!' $$;
```

Call it with or without an argument:

```sql
SELECT practice.greet('Mina');
SELECT practice.greet();
```

## 6. Dynamic SQL

Dynamic SQL builds a statement at runtime. Use it only when object identifiers must vary. For identifiers, use `format('%I', identifier)`; for data values, use `USING` parameters:

```sql
CREATE OR REPLACE FUNCTION practice.count_rows(table_schema text, table_name text)
RETURNS bigint
LANGUAGE plpgsql
AS $$
DECLARE
  row_count bigint;
BEGIN
  EXECUTE format('SELECT count(*) FROM %I.%I', table_schema, table_name)
    INTO row_count;

  RETURN row_count;
END;
$$;
```

In dynamic queries with values:

```sql
EXECUTE format('SELECT count(*) FROM %I.%I WHERE active = $1',
               table_schema, table_name)
INTO row_count
USING true;
```

Never concatenate raw user input into SQL. Identifiers cannot be passed as ordinary bind values; quote identifiers with format's `%I`. Data values should be supplied with `USING`.

## 7. Permissions and security

Functions execute with privileges according to their security mode. SECURITY DEFINER functions can run with the owner's privileges and must be carefully written: set a safe search_path, fully qualify objects, validate inputs, and grant execute privileges narrowly. Do not use SECURITY DEFINER casually.

## Exercises

1. Create a SQL function that returns 10% of a numeric input.
2. What is the difference between a function and a procedure at the call site?
3. What does a function's volatility label communicate?
4. Which formatting placeholder safely quotes an SQL identifier in format()?
5. How should a dynamic SQL query pass ordinary values?
6. Why is raw string concatenation dangerous?
7. What risk does SECURITY DEFINER create?

## Challenges

### Challenge A: Reusable product lookup

Create a SQL function that accepts a product ID and returns its product name and price, or an empty result if no product matches.

### Challenge B: Safe dynamic count

Write a function that counts rows in a specified schema/table using quoted identifiers. Validate permissions and do not accept arbitrary SQL fragments.

### Challenge C: Audit procedure

Sketch a procedure that updates an order status and inserts a row into an audit table in the same transaction context. Identify what should happen if either statement fails.

## Answer key

1. `CREATE FUNCTION practice.ten_percent(n numeric) RETURNS numeric LANGUAGE sql IMMUTABLE AS $$ SELECT n * 0.10 $$;`
2. Functions are used in expressions or SELECT; procedures are invoked with CALL.
3. Whether calls can be assumed constant, stable for a statement, or variable/side-effecting.
4. `%I`.
5. Use EXECUTE ... USING parameters.
6. Untrusted text can alter SQL syntax and cause SQL injection or malformed queries.
7. It can expose the owner's privileges to callers if inputs, object resolution, or execute grants are unsafe.
8. **Challenge A:** Use `RETURNS TABLE(product_name text, unit_price numeric)` and SELECT from `shop.products` where ID matches the parameter.
9. **Challenge B:** Use `format('%I.%I', schema_arg, table_arg)` for identifiers and never interpolate arbitrary SQL; limit callable roles and allowed schemas as needed.
10. **Challenge C:** If either update or audit insert fails, the transaction should roll back both changes; the caller should handle and report the error.

## Key takeaways

- Functions return values or rows; procedures are called with CALL.
- Choose volatility accurately.
- Dynamic SQL needs identifier quoting and value parameters.
- SECURITY DEFINER functions require careful threat modeling.
- Keep functions focused and document side effects.

## Further reading

- [CREATE FUNCTION](https://www.postgresql.org/docs/current/sql-createfunction.html)
- [CREATE PROCEDURE](https://www.postgresql.org/docs/current/sql-createprocedure.html)
- [PL/pgSQL Dynamic Commands](https://www.postgresql.org/docs/current/plpgsql-statements.html#PLPGSQL-STATEMENTS-EXECUTING-DYN)
- [Function Volatility Categories](https://www.postgresql.org/docs/current/xfunc-volatility.html)
