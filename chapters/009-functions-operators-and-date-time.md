# Chapter 009: Functions, Operators, and Date/Time

## Learning goals

You will use built-in functions, common text and numeric operators, date/time types, intervals, and time-zone-aware timestamps.

## 1. Functions transform or calculate values

A function takes input and returns a value. PostgreSQL includes functions for text, numbers, dates, JSON, aggregates, and more.

Examples:

```sql
SELECT lower('POSTGRES') AS lowercase,
       upper('sql') AS uppercase,
       length('database') AS character_count;

SELECT round(12.345::numeric, 2) AS rounded,
       abs(-7) AS positive_value;
```

Functions can accept columns:

```sql
SELECT product_name,
       round(unit_price * 1.10, 2) AS price_with_tax_example
FROM shop.products;
```

This is only a calculation example, not tax advice or a complete pricing rule.

## 2. Common text operations

```sql
SELECT
  trim('  hello  ') AS trimmed,
  substring('PostgreSQL' FROM 1 FOR 4) AS prefix,
  replace('blue pen', 'blue', 'black') AS changed_text;
```

Pattern matching uses `LIKE` or PostgreSQL's `ILIKE`:

```sql
SELECT product_name
FROM shop.products
WHERE product_name ILIKE '%lamp%';
```

A leading wildcard can make index use less straightforward. Optimize only after measuring a real workload.

## 3. NULL-aware functions

`COALESCE` selects the first non-NULL argument:

```sql
SELECT COALESCE(NULL, NULL, 'not provided') AS display_value;
```

`NULLIF` returns NULL if two expressions are equal:

```sql
SELECT 100::numeric / NULLIF(denominator, 0)
FROM (VALUES (4), (0)) AS v(denominator);
```

The zero denominator produces NULL instead of raising division-by-zero. Choose a user-facing representation separately.

## 4. Current date and time

Useful functions include:

```sql
SELECT current_date;
SELECT current_time;
SELECT current_timestamp;
SELECT now();
```

In PostgreSQL, `now()` and `current_timestamp` represent the start time of the current transaction. `clock_timestamp()` returns the actual wall-clock time when called and can change within a transaction.

Use types deliberately:

- `date`: a calendar date.
- `time`: a time of day.
- `timestamp without time zone`: local date and clock time without zone context.
- `timestamp with time zone` / `timestamptz`: an instant, displayed using the session time zone.

## 5. Time zones and instants

Set a session time zone for the current connection:

```sql
SHOW TIME ZONE;
SET TIME ZONE 'UTC';
SELECT current_timestamp;
```

A `timestamptz` input with an offset is converted to an instant:

```sql
SELECT '2026-12-11 12:00:00+05:30'::timestamptz;
```

The result may display in a different offset based on your session time zone, but it represents the same instant. PostgreSQL does not retain the original input zone name with the stored instant. If an application's business rules need a user's named zone, store that zone separately, often as a text identifier such as `Asia/Kolkata`.

Do not use a plain timestamp for an event that must identify a globally unambiguous instant unless your application has another clear convention.

## 6. Intervals and date arithmetic

An interval represents a span of time:

```sql
SELECT current_date + 7 AS next_week;
SELECT current_timestamp + interval '90 minutes' AS later_today;
SELECT date '2026-01-31' + interval '1 month' AS one_month_later;
```

Month arithmetic can vary in result due to differing month lengths. Prefer explicit rules for billing and calendar schedules.

Extract date parts:

```sql
SELECT extract(year FROM date '2026-12-11') AS year_number,
       extract(month FROM date '2026-12-11') AS month_number;
```

Format for display with `to_char`:

```sql
SELECT to_char(current_date, 'YYYY-MM-DD') AS formatted_date;
```

Keep date/time values typed in queries and application logic; formatting them as text is usually a presentation step.

## 7. Determinism and volatility (intro)

Some functions always return the same result for the same inputs, while others depend on time, configuration, or database state. For example, `lower('ABC')` is stable for a given locale, while `current_timestamp` depends on the current transaction. This matters when designing generated columns, indexes, and caching. PostgreSQL documents function volatility categories; do not mark custom functions incorrectly.

## Exercises

1. Use `upper()` to convert `hello` to uppercase.
2. Find the length of the text `Postgres`.
3. What is the difference between `now()` and `clock_timestamp()` in a long transaction?
4. Which type should represent a birthday? Which type should represent a log event instant?
5. Add an interval of 30 days to a date. What caveat exists when using months instead?
6. Why might a `timestamptz` display differently on two connections?
7. Use `COALESCE` to show `'n/a'` when a value is NULL.

## Challenges

### Challenge A: Date window

Query orders from the last 7 days. Use a clear timestamp comparison and explain the time zone assumption.

### Challenge B: Normalize a search

Find products where a case-insensitive search phrase appears in the name. Return the trimmed name in the output.

### Challenge C: Convert an instant

Interpret `2026-12-11 09:00:00+00` in `Asia/Kolkata`. Use `AT TIME ZONE` and explain the result's type.

## Answer key

1. `SELECT upper('hello');` returns `HELLO`.
2. `SELECT length('Postgres');` returns `8`.
3. `now()` is fixed at transaction start; `clock_timestamp()` reflects the wall clock at each call.
4. Birthday: `date`. Log event: `timestamptz`.
5. `SELECT date '2026-01-01' + 30;` returns a date 30 days later. Months have different lengths, so adding a month near month-end can have surprising calendar results.
6. A timestamptz represents an instant but is displayed using each session's configured time zone.
7. `SELECT COALESCE(nullable_column, 'n/a') FROM ...;`
8. **Challenge A:** `SELECT order_id, ordered_at FROM shop.orders WHERE ordered_at >= current_timestamp - interval '7 days' ORDER BY ordered_at;` It uses the server/session timestamp interpretation; for globally consistent events, store and compare timestamptz values.
9. **Challenge B:** `SELECT trim(product_name) FROM shop.products WHERE product_name ILIKE '%pen%';`
10. **Challenge C:** `SELECT timestamp with time zone '2026-12-11 09:00:00+00' AT TIME ZONE 'Asia/Kolkata';` returns a local timestamp without zone, showing the clock time corresponding to that instant in that zone.

## Key takeaways

- Built-in functions make SQL expressive.
- Keep values typed; format at the presentation layer.
- Use `timestamptz` for instants and retain a named zone separately when needed.
- `now()` is transaction-stable; `clock_timestamp()` is wall-clock time.
- Calendar arithmetic needs deliberate business rules.

## Further reading

- [Functions and Operators](https://www.postgresql.org/docs/current/functions.html)
- [Date/Time Functions](https://www.postgresql.org/docs/current/functions-datetime.html)
- [Date/Time Types](https://www.postgresql.org/docs/current/datatype-datetime.html)
- [Conditional Expressions](https://www.postgresql.org/docs/current/functions-conditional.html)
