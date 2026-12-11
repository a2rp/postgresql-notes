# Chapter 024: PL/pgSQL Fundamentals

## Learning goals

You will run an anonymous PL/pgSQL block, declare variables, use IF and loops, assign query results, and understand when procedural code belongs in PostgreSQL.

## 1. What is PL/pgSQL?

PL/pgSQL is PostgreSQL's procedural language. SQL describes data operations; PL/pgSQL adds variables, conditions, loops, and exception handling. It is commonly used for functions, procedures, triggers, and DO blocks.

Use procedural code when the logic belongs close to the data and benefits from a database-side transaction. Keep business logic understandable and avoid moving every application rule into stored code without a reason.

## 2. An anonymous DO block

A DO block runs procedural code once and does not create a permanent function:

```sql
DO $$
BEGIN
  RAISE NOTICE 'Hello from PL/pgSQL';
END;
$$ LANGUAGE plpgsql;
```

The dollar-quoted body avoids escaping single quotes. The language is usually installed by default in PostgreSQL.

## 3. Variables and assignment

Declare variables in the DECLARE section:

```sql
DO $$
DECLARE
  item_count integer;
  message_text text := 'Starting';
BEGIN
  SELECT count(*) INTO item_count
  FROM shop.products;

  RAISE NOTICE '%: % products found', message_text, item_count;
END;
$$;
```

Assignment can also use `:=`. A `SELECT ... INTO` in PL/pgSQL assigns query output to variables; it is different from SQL's `SELECT INTO new_table` syntax.

For a query that should return exactly one row, `INTO STRICT` raises an exception if it returns none or more than one:

```sql
SELECT product_name INTO STRICT message_text
FROM shop.products
WHERE product_id = 1;
```

## 4. IF and CASE

```sql
DO $$
DECLARE
  item_count integer;
BEGIN
  SELECT count(*) INTO item_count FROM shop.products;

  IF item_count = 0 THEN
    RAISE NOTICE 'No products';
  ELSIF item_count < 10 THEN
    RAISE NOTICE 'A small catalog';
  ELSE
    RAISE NOTICE 'Catalog has % products', item_count;
  END IF;
END;
$$;
```

Use `CASE` expressions for value selection within SQL; use procedural IF when choosing control flow.

## 5. Loops

A simple integer loop:

```sql
DO $$
DECLARE
  n integer;
BEGIN
  FOR n IN 1..3 LOOP
    RAISE NOTICE 'Step %', n;
  END LOOP;
END;
$$;
```

Loop through query results:

```sql
DO $$
DECLARE
  product_row record;
BEGIN
  FOR product_row IN
    SELECT product_id, product_name
    FROM shop.products
    ORDER BY product_id
  LOOP
    RAISE NOTICE '%: %', product_row.product_id, product_row.product_name;
  END LOOP;
END;
$$;
```

Prefer set-based SQL when it can express the task clearly. A loop that updates rows one by one may be slower and harder to maintain than one UPDATE statement.

## 6. Exceptions

Use an EXCEPTION block to handle expected failures:

```sql
DO $$
BEGIN
  INSERT INTO shop.customers (full_name, email)
  VALUES ('Sample Person', 'sample@example.test');
EXCEPTION
  WHEN unique_violation THEN
    RAISE NOTICE 'That email already exists';
END;
$$;
```

Exceptions can be expensive and should not be used as ordinary branching when a simple condition is available. In an exception block, PostgreSQL rolls back the effects of the protected block before entering the handler.

## 7. Block structure and scope

PL/pgSQL blocks can be nested. Variables declared in an outer block are visible to inner blocks unless shadowed. Use clear names and avoid ambiguous names that conflict with table columns. Qualify table columns with aliases in SQL statements.

## Exercises

1. What extra capability does PL/pgSQL add to SQL?
2. Write a DO block that prints `Practice time`.
3. Declare an integer variable and assign the product count to it.
4. What does INTO STRICT do if a query returns no row?
5. Write an IF condition for a count equal to zero.
6. Why are set-based SQL updates usually preferred over loops?
7. What does an exception handler catch?

## Challenges

### Challenge A: Report inventory

Write a DO block that calculates the number of products and prints a notice with the count.

### Challenge B: Guard a result

Use SELECT INTO STRICT to retrieve a product name by ID. Explain what happens if the ID is missing or duplicated.

### Challenge C: Compare loop and set-based approaches

Write a loop that prints product names, then write one SELECT that returns them. Explain which approach is simpler for returning data to a client.

## Answer key

1. Variables, conditional flow, loops, and exception handling.
2. `DO $$ BEGIN RAISE NOTICE 'Practice time'; END; $$;`
3. `DECLARE n integer; BEGIN SELECT count(*) INTO n FROM shop.products; END;`
4. It raises a no_data_found exception; it also raises too_many_rows if multiple rows are returned.
5. `IF item_count = 0 THEN ... END IF;`
6. A set-based statement lets PostgreSQL optimize the operation and avoids per-row procedural overhead.
7. It handles a matching runtime error condition inside the protected PL/pgSQL block.
8. **Challenge A:** Declare `n integer`, SELECT count(*) INTO n, then `RAISE NOTICE 'Products: %', n;`.
9. **Challenge B:** The query must return exactly one row; otherwise SELECT INTO STRICT raises no_data_found or too_many_rows.
10. **Challenge C:** A loop can print each row as a notice, but a SELECT naturally returns a result set to the client and is usually simpler.

## Key takeaways

- PL/pgSQL adds procedural control around SQL.
- DO blocks are temporary; functions and procedures are reusable stored objects.
- Use variables, IF, loops, and exceptions deliberately.
- Prefer a single set-based SQL statement when it expresses the operation.
- Use INTO STRICT when exactly one result is required.

## Further reading

- [PL/pgSQL Overview](https://www.postgresql.org/docs/current/plpgsql-overview.html)
- [PL/pgSQL Structure](https://www.postgresql.org/docs/current/plpgsql-structure.html)
- [Control Structures](https://www.postgresql.org/docs/current/plpgsql-control-structures.html)
- [Errors and Messages](https://www.postgresql.org/docs/current/plpgsql-errors-and-messages.html)
