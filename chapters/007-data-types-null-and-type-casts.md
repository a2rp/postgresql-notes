# Chapter 007: Data Types, NULL, and Type Casts

## Learning goals

You will choose suitable PostgreSQL data types, understand what `NULL` means, test for missing values correctly, and convert values with casts.

## 1. Why data types matter

A column's data type tells PostgreSQL what kind of value it stores and which operations make sense. Choosing a good type helps validate data, store it appropriately, and query it correctly.

Common types:

| Type | Good for | Example |
| --- | --- | --- |
| `smallint`, `integer`, `bigint` | Whole numbers | quantity, identifier |
| `numeric(p, s)` | Exact decimal values | money-like amounts |
| `real`, `double precision` | Approximate scientific values | measurements |
| `text`, `varchar(n)` | Text | name, description |
| `boolean` | true/false | active flag |
| `date` | Calendar date | birth date |
| `time`, `timestamp` | Time or local date-time | scheduled time |
| `timestamptz` | A point in time with time-zone-aware input/output | event timestamp |
| `uuid` | UUID identifier | distributed ID |
| `jsonb` | Flexible JSON documents | metadata |

Use a date type for a date, not text. This lets PostgreSQL compare dates chronologically and validate them.

## 2. Exact and approximate numbers

For currency-like values, `numeric` stores decimal values exactly within its declared precision:

```sql
SELECT 0.10::numeric + 0.20::numeric AS exact_sum;
```

It returns `0.30`.

Floating-point types such as `real` and `double precision` are approximate. They are useful for scientific calculations but may not represent every decimal exactly.

PostgreSQL integer division truncates the fractional part:

```sql
SELECT 7 / 2 AS integer_result;           -- 3
SELECT 7::numeric / 2 AS decimal_result;   -- 3.5000000000000000
```

## 3. NULL means unknown or absent

`NULL` is not zero, an empty string, false, or the word "null". It represents a missing or unknown value.

Comparisons with NULL usually produce **unknown**:

```sql
SELECT NULL = NULL;       -- NULL (unknown), not true
SELECT NULL <> 5;         -- NULL (unknown)
```

Therefore this does not find missing email addresses:

```sql
-- Wrong:
SELECT * FROM some_table WHERE email = NULL;
```

Use:

```sql
SELECT * FROM some_table WHERE email IS NULL;
SELECT * FROM some_table WHERE email IS NOT NULL;
```

The `IS NULL` test returns true or false.

## 4. Three-valued logic

A condition can be true, false, or unknown. A `WHERE` clause keeps only rows where its condition is true. False and unknown rows are both filtered out.

For example:

```sql
SELECT NULL AND true AS unknown_and_true;
SELECT NULL OR true AS unknown_or_true;
SELECT NOT NULL AS unknown_not;
```

Results are unknown, true, and unknown. This can surprise beginners when a nullable column is involved. Decide deliberately how missing values should behave.

## 5. Defaults and NOT NULL

Use a default when a sensible value should be supplied automatically:

```sql
CREATE TABLE practice.tasks (
  task_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  title text NOT NULL,
  is_done boolean NOT NULL DEFAULT false,
  created_at timestamptz NOT NULL DEFAULT now(),
  due_on date
);
```

Here `due_on` may be missing, but `title`, `is_done`, and `created_at` must have values. A default is applied when a column is omitted, not when an explicit NULL is provided.

```sql
INSERT INTO practice.tasks (title) VALUES ('Read the NULL chapter');
```

This gets the default Boolean and timestamp, while `due_on` remains NULL.

## 6. Type casts

A cast converts a value from one type to another. PostgreSQL supports standard `CAST` syntax and the PostgreSQL `::` shorthand:

```sql
SELECT CAST('42' AS integer) AS standard_cast;
SELECT '42'::integer AS postgres_cast;
SELECT '2026-12-11'::date AS parsed_date;
```

A cast can fail if the text is not valid for the target type:

```sql
SELECT 'forty-two'::integer;
```

This raises an error. Validate untrusted input in application logic and use parameters with appropriate types.

## 7. COALESCE and NULLIF

`COALESCE` returns the first non-NULL argument:

```sql
SELECT COALESCE(NULL, 'unknown') AS display_name;
```

`NULLIF(a, b)` returns NULL when its arguments are equal; otherwise it returns `a`:

```sql
SELECT numerator / NULLIF(denominator, 0) AS safe_ratio;
```

This avoids division by zero by producing NULL when the denominator is zero. It does not decide whether NULL is the right business result; that is a design decision.

## 8. Text and time-zone choices

PostgreSQL `text` is a flexible string type. Use a length limit only when the limit is a real domain rule. A `varchar(20)` rejects values longer than 20 characters, while `text` does not impose that limit.

A `timestamp without time zone` is a local clock reading, not an unambiguous point in time. `timestamptz` stores an instant internally and displays it according to the session time zone. It does not preserve the original named time zone. Chapter 009 discusses time functions and time-zone handling.

## Exercises

1. Choose a type for a person's birth date, a yes/no subscription flag, a quantity, and an exact price.
2. What is wrong with `WHERE email = NULL`?
3. What rows does a WHERE condition keep if it evaluates to false or unknown?
4. What does `COALESCE(NULL, NULL, 'fallback')` return?
5. Why can `7 / 2` differ from `7::numeric / 2`?
6. What is the difference between a default and `NOT NULL`?
7. When is `timestamptz` usually more suitable than plain `timestamp`?

## Challenges

### Challenge A: Design a task table

Create `practice.learning_tasks` with an identity primary key, required title, optional due date, nonnegative estimated minutes, a Boolean completion flag defaulting to false, and a creation timestamp defaulting to now.

### Challenge B: Find missing data

Insert three rows into the new table, leaving one due date NULL. Write a query that finds only rows without a due date.

### Challenge C: Handle blank numeric input

Explain why casting arbitrary user input directly to integer can fail. Describe how parameterized queries and application-side validation reduce risk.

## Answer key

1. Birth date: `date`; flag: `boolean`; quantity: `integer`; exact price: `numeric(p, 2)` with suitable precision.
2. Equality with NULL evaluates to unknown. Use `IS NULL`.
3. Only true rows are kept. False and unknown rows are filtered out.
4. `fallback`.
5. With two integer operands, PostgreSQL performs integer division and drops the fractional portion. Casting one operand to numeric yields decimal division.
6. A default supplies a value when the column is omitted. `NOT NULL` prohibits a missing value. A column can have one, both, or neither.
7. Use `timestamptz` for a real-world instant such as an event or log timestamp, especially when users or servers operate across time zones.
8. **Challenge A sample:**
   ```sql
   CREATE TABLE practice.learning_tasks (
     task_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
     title text NOT NULL,
     due_on date,
     estimated_minutes integer NOT NULL CHECK (estimated_minutes >= 0),
     is_done boolean NOT NULL DEFAULT false,
     created_at timestamptz NOT NULL DEFAULT now()
   );
   ```
9. **Challenge B:** `SELECT * FROM practice.learning_tasks WHERE due_on IS NULL;`
10. **Challenge C:** Invalid text such as `abc` cannot be converted to an integer and raises an error. Bound parameters keep data separate from SQL syntax; application validation can reject invalid input with a helpful message before sending it.

## Key takeaways

- Types describe the values a column is allowed to hold.
- Use `numeric` for exact decimal amounts and floating-point types for approximate calculations.
- NULL is a missing/unknown value; test it with `IS NULL`.
- Defaults and `NOT NULL` enforce different rules.
- Casts are useful, but invalid conversions can fail.

## Further reading

- [Data Types](https://www.postgresql.org/docs/current/datatype.html)
- [Numeric Types](https://www.postgresql.org/docs/current/datatype-numeric.html)
- [Date/Time Types](https://www.postgresql.org/docs/current/datatype-datetime.html)
- [Conditional Expressions](https://www.postgresql.org/docs/current/functions-conditional.html)
- [Comparison Predicates](https://www.postgresql.org/docs/current/functions-comparison.html)
