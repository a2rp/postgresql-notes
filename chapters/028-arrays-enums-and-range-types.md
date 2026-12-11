# Chapter 028: Arrays, Enums, and Range Types

## Learning goals

You will define and query PostgreSQL arrays, create an enum type, use range types for intervals, and decide when a separate relational table is a better model.

## 1. Arrays

PostgreSQL arrays store multiple values of the same type in one column:

```sql
CREATE TABLE practice.articles (
  article_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  title text NOT NULL,
  tags text[] NOT NULL DEFAULT '{}'
);

INSERT INTO practice.articles (title, tags)
VALUES ('PostgreSQL basics', ARRAY['sql', 'database', 'beginner']);
```

Arrays are useful for small, bounded collections, but they are not automatically a replacement for a normalized child table. If each tag needs its own metadata, foreign key, or frequent updates, use a relational table.

Array indexing starts at 1 in PostgreSQL:

```sql
SELECT tags[1] AS first_tag
FROM practice.articles;
```

Search for an element:

```sql
SELECT title
FROM practice.articles
WHERE 'sql' = ANY(tags);
```

Containment operators include `@>` and `<@`; GIN can index supported array queries:

```sql
CREATE INDEX articles_tags_gin_idx
ON practice.articles USING gin (tags);
```

## 2. Update and unnest arrays

Append one element:

```sql
UPDATE practice.articles
SET tags = array_append(tags, 'tutorial')
WHERE article_id = 1;
```

Turn elements into rows:

```sql
SELECT article_id, unnest(tags) AS tag
FROM practice.articles;
```

Array functions provide additional operations; check their behavior for NULL and empty arrays.

## 3. Enumerated types

An enum type defines a fixed list of labels:

```sql
CREATE TYPE practice.ticket_status AS ENUM
  ('new', 'in_progress', 'resolved');

CREATE TABLE practice.tickets (
  ticket_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  title text NOT NULL,
  status practice.ticket_status NOT NULL DEFAULT 'new'
);
```

Enums are type-safe and compact, but changing or removing labels is more involved than changing rows in a lookup table. Use an enum when the set is stable and tightly controlled. If statuses need descriptions, permissions, localization, or frequent changes, consider a lookup table.

## 4. Range types

A range represents an interval of values. PostgreSQL includes ranges such as `int4range`, `int8range`, `numrange`, `daterange`, `tsrange`, and `tstzrange`.

```sql
SELECT daterange(date '2026-01-01', date '2026-02-01', '[)') AS january;
```

The `[)` bounds mean inclusive lower bound and exclusive upper bound. This convention makes adjacent intervals easier to represent without overlap.

Containment:

```sql
SELECT daterange(date '2026-01-01', date '2026-02-01', '[)')
       @> date '2026-01-15' AS is_in_january;
```

Overlap:

```sql
SELECT daterange(date '2026-01-01', date '2026-02-01', '[)')
       && daterange(date '2026-01-20', date '2026-02-10', '[)')
       AS ranges_overlap;
```

## 5. Preventing overlapping reservations

Range types pair with exclusion constraints for rules such as “a room cannot have overlapping bookings.” The `btree_gist` extension can provide GiST equality support for scalar columns:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE practice.room_bookings (
  room_id integer NOT NULL,
  during tstzrange NOT NULL,
  EXCLUDE USING gist (
    room_id WITH =,
    during WITH &&
  )
);
```

This prevents two rows for the same room whose time ranges overlap. Extensions and permissions may need administrator setup; test the exact behavior in your version.

## 6. Choose the right model

- Use an array for a small, bounded list of simple values that is read/written with its parent.
- Use a child table when items need relationships, constraints, independent updates, or frequent joins.
- Use an enum for a small, stable set of labels.
- Use a lookup table for evolving values with extra metadata.
- Use range types for intervals and overlap/containment rules.

## Exercises

1. What is the first index of a PostgreSQL array?
2. When might a tag child table be better than a text array?
3. What limitation should you consider before choosing an enum?
4. What do `@>` and `&&` mean for ranges?
5. What does the `[)` range bound notation mean?
6. Which constraint can prevent overlapping time ranges?
7. Why use a lookup table for frequently changing statuses?

## Challenges

### Challenge A: Search tags

Insert two articles with tags and query for those containing `sql`.

### Challenge B: Check a date range

Create a daterange for one calendar month using inclusive start and exclusive next-month start. Test a date inside and a date at the upper boundary.

### Challenge C: Booking conflict

Create the room booking table and attempt to insert overlapping intervals for the same room. Then insert an overlapping interval for a different room. Explain outcomes.

## Answer key

1. 1.
2. When tags have their own IDs/metadata, require foreign keys, or need independent updates and analytics.
3. Enum labels are harder to remove/reorder or evolve than rows in a lookup table.
4. For ranges, `@>` tests containment; `&&` tests overlap.
5. The lower endpoint is included and the upper endpoint is excluded.
6. An exclusion constraint, often using GiST.
7. Lookup rows can carry metadata and change through ordinary DML without type migrations.
8. **Challenge A:** `SELECT title FROM practice.articles WHERE 'sql' = ANY(tags);` or use array containment.
9. **Challenge B:** `daterange(date '2026-06-01', date '2026-07-01', '[)')`; June 30 is included, July 1 excluded.
10. **Challenge C:** Same-room overlapping ranges violate the exclusion constraint; another room can overlap because its room_id differs.

## Key takeaways

- Arrays are useful but do not replace relational tables in every case.
- PostgreSQL array indexes begin at 1.
- Enums work best for small stable vocabularies.
- Range types model intervals and support overlap/containment operators.
- Exclusion constraints can enforce no-overlap rules.

## Further reading

- [Arrays](https://www.postgresql.org/docs/current/arrays.html)
- [Enumerated Types](https://www.postgresql.org/docs/current/datatype-enum.html)
- [Range Types](https://www.postgresql.org/docs/current/rangetypes.html)
- [Exclusion Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-EXCLUSION)
