# Chapter 012: Constraints and Data Integrity

## Learning goals

You will use primary keys, foreign keys, unique, not-null, check, and exclusion constraints to make invalid data harder to store.

## 1. Why enforce rules in the database?

Applications can contain bugs, and several programs may write to the same database. A rule checked only in one screen can be bypassed by another script. Database constraints protect the data at its shared boundary.

A constraint rejects a change that would make the database violate a declared rule. Prefer constraints for rules that can be expressed in the database; application validation is still useful for friendly messages.

## 2. Primary keys

A primary key uniquely identifies every row and cannot be NULL:

```sql
CREATE TABLE practice.departments (
  department_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  department_name text NOT NULL
);
```

A table has one primary-key constraint, which can contain multiple columns. A primary key automatically creates a unique index.

A composite key example:

```sql
CREATE TABLE practice.memberships (
  user_id integer NOT NULL,
  group_id integer NOT NULL,
  joined_on date NOT NULL DEFAULT current_date,
  PRIMARY KEY (user_id, group_id)
);
```

This permits a user to join a group once.

## 3. UNIQUE and NOT NULL

`UNIQUE` prevents duplicate values:

```sql
CREATE TABLE practice.accounts (
  account_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email text NOT NULL UNIQUE
);
```

In PostgreSQL, a regular unique constraint allows multiple NULL values by default, because NULL values are treated as distinct for uniqueness. If your rule requires only one missing value or treats nulls as equal, learn the version-supported `NULLS NOT DISTINCT` unique constraint option and confirm it matches the application rule.

`NOT NULL` requires a value:

```sql
display_name text NOT NULL
```

Use both when a value must exist and must be unique.

## 4. Foreign keys

A foreign key requires a value to match a referenced key:

```sql
CREATE TABLE practice.department_staff (
  staff_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  department_id integer NOT NULL
    REFERENCES practice.departments(department_id)
);
```

Now staff cannot refer to a nonexistent department. The referenced column must be backed by a primary key or unique constraint.

When a referenced row is deleted or updated, PostgreSQL can reject the operation or apply an action such as `ON DELETE CASCADE`, `SET NULL`, or `RESTRICT`. Choose these actions carefully: cascading deletion may remove many dependent records.

Foreign keys do not automatically index the referencing columns. Add indexes when queries or delete/update checks need them.

## 5. CHECK constraints

A check constraint evaluates a Boolean expression for each row:

```sql
CREATE TABLE practice.events (
  event_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  title text NOT NULL,
  starts_at timestamptz NOT NULL,
  ends_at timestamptz NOT NULL,
  CHECK (ends_at > starts_at)
);
```

A CHECK passes when its expression is true or NULL; it rejects false. If a field is required, pair the check with NOT NULL. For example, `CHECK (price >= 0)` alone does not reject NULL.

Do not use CHECK constraints for cross-row rules such as “no overlapping reservations” without understanding concurrency. PostgreSQL has exclusion constraints for some such rules.

## 6. Add and validate constraints

Add a constraint to an existing table:

```sql
ALTER TABLE shop.products
ADD CONSTRAINT products_price_nonnegative
CHECK (unit_price >= 0);
```

If existing rows violate the condition, PostgreSQL rejects the constraint. For large production tables, constraint rollout can require a staged plan, validation, and locks; consult current PostgreSQL guidance.

A descriptive constraint name makes errors and maintenance easier.

## 7. Deferrable constraints (intro)

Some foreign-key and unique constraints can be declared deferrable. A deferred constraint is checked at transaction commit rather than after each statement. This can help with certain multi-step reorderings, but it adds complexity. Use it only when the workflow needs it and document the reason.

## Exercises

1. Which constraint guarantees row identity?
2. Add a unique constraint to `practice.accounts.email`.
3. What does a foreign key prevent?
4. Does `CHECK (quantity > 0)` by itself prohibit NULL?
5. What could `ON DELETE CASCADE` do?
6. Why might a foreign-key column also need an index?
7. Design a table where a reservation end time must be later than its start time.

## Challenges

### Challenge A: Enforce a course enrollment

Create `practice.courses`, `practice.learners`, and `practice.enrollments`. Make IDs primary keys, prevent duplicate enrollment of the same learner in the same course, and add foreign keys.

### Challenge B: Protect valid scores

Add a check constraint that a course score is between 0 and 100 inclusive. Ensure NULL is rejected if scores are required.

### Challenge C: Choose delete behavior

For a learner account, explain whether deleting a learner should cascade to enrollment history, be restricted, or use a soft-delete flag. Give a reason based on a real application's retention requirements.

## Answer key

1. A primary key.
2. `ALTER TABLE practice.accounts ADD CONSTRAINT accounts_email_unique UNIQUE (email);`
3. It prevents a row from referencing a missing key in the parent table.
4. No. A CHECK expression that evaluates to NULL is accepted. Add NOT NULL if absence is invalid.
5. It may automatically delete referencing child rows. This can remove history, so use it only when that is intended.
6. It can speed up joins and help PostgreSQL find referencing rows when a parent row is updated or deleted. The index choice depends on workload.
7. `CHECK (ends_at > starts_at)` with both fields NOT NULL.
8. **Challenge A:** Each table has its own identity primary key; `enrollments` has foreign keys to learner/course and `UNIQUE (learner_id, course_id)` or that pair as its primary key.
9. **Challenge B:** `score numeric NOT NULL CHECK (score BETWEEN 0 AND 100)`.
10. **Challenge C:** Answers vary. Restricting preserves history; cascade deletes history; soft-delete retains records while marking the learner inactive. Choose according to privacy, audit, and retention obligations.

## Key takeaways

- Constraints protect data no matter which client writes it.
- Use primary keys for identity and foreign keys for relationships.
- CHECK rules must be paired with NOT NULL when NULL is not valid.
- Cascades can delete dependent data.
- Constraint names and rollout plans matter.

## Further reading

- [Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
- [CREATE TABLE](https://www.postgresql.org/docs/current/sql-createtable.html)
