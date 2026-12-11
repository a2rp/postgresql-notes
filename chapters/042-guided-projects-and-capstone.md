# Chapter 042: Guided Projects and Capstone

## Learning goals

This chapter combines schema design, constraints, joins, aggregation, transactions, indexing, and application practices in one small library project. Work through the requirements first, then compare your solution with the answer key.

## Project: Community Library

Build a small database that tracks books, members, and loans. A member can borrow many books over time. A book can be loaned many times over time, but it cannot have two active loans at the same time.

### Requirements

- Store books with title, author, and ISBN.
- Store members with a name and unique email.
- Store each loan's book, member, checkout date, due date, and optional return date.
- Reject a due date earlier than checkout.
- Prevent a book from being checked out again while it has an active loan.
- Find overdue loans and count a member's current active loans.
- Record an audit trail when a loan is returned.

Use a disposable database. If you are using a shared server, create a dedicated schema and avoid destructive cleanup.

## 1. Create the project schema and tables

```sql
CREATE SCHEMA library_lab;

CREATE TABLE library_lab.books (
  book_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  isbn text NOT NULL UNIQUE,
  title text NOT NULL,
  author text NOT NULL,
  published_on date
);

CREATE TABLE library_lab.members (
  member_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  full_name text NOT NULL,
  email text NOT NULL UNIQUE,
  joined_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE library_lab.loans (
  loan_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  book_id bigint NOT NULL REFERENCES library_lab.books(book_id),
  member_id bigint NOT NULL REFERENCES library_lab.members(member_id),
  checked_out_on date NOT NULL DEFAULT current_date,
  due_on date NOT NULL,
  returned_on date,
  CHECK (due_on >= checked_out_on),
  CHECK (returned_on IS NULL OR returned_on >= checked_out_on)
);
```

Prevent more than one active loan per book with a partial unique index:

```sql
CREATE UNIQUE INDEX one_active_loan_per_book
ON library_lab.loans (book_id)
WHERE returned_on IS NULL;
```

This prevents concurrent inserts from creating two active loans for the same book. A pre-check in application code alone would have a race condition.

## 2. Insert sample records

```sql
INSERT INTO library_lab.books (isbn, title, author, published_on)
VALUES
  ('9780000000001', 'SQL for Everyone', 'A. Reader', '2022-01-01'),
  ('9780000000002', 'The Practical Database', 'B. Builder', '2023-06-15'),
  ('9780000000003', 'Learning PostgreSQL', 'C. Query', '2024-03-10')
RETURNING book_id, title;

INSERT INTO library_lab.members (full_name, email)
VALUES
  ('Asha Kumar', 'asha@example.test'),
  ('Ravi Shah', 'ravi@example.test')
RETURNING member_id, full_name;
```

Generated IDs may differ if you rerun the setup. Use SELECT queries or RETURNING; do not assume the IDs.

Example loan using a lookup:

```sql
INSERT INTO library_lab.loans (book_id, member_id, checked_out_on, due_on)
SELECT b.book_id, m.member_id, current_date, current_date + 14
FROM library_lab.books AS b
CROSS JOIN library_lab.members AS m
WHERE b.isbn = '9780000000001'
  AND m.email = 'asha@example.test'
RETURNING loan_id, book_id, member_id, due_on;
```

## 3. Query active loans and overdue items

Active loans:

```sql
SELECT l.loan_id, b.title, m.full_name, l.checked_out_on, l.due_on
FROM library_lab.loans AS l
JOIN library_lab.books AS b ON b.book_id = l.book_id
JOIN library_lab.members AS m ON m.member_id = l.member_id
WHERE l.returned_on IS NULL
ORDER BY l.due_on, l.loan_id;
```

Overdue loans:

```sql
SELECT l.loan_id, b.title, m.full_name, l.due_on,
       current_date - l.due_on AS days_overdue
FROM library_lab.loans AS l
JOIN library_lab.books AS b ON b.book_id = l.book_id
JOIN library_lab.members AS m ON m.member_id = l.member_id
WHERE l.returned_on IS NULL
  AND l.due_on < current_date
ORDER BY l.due_on;
```

## 4. Count current loans per member

Keep members with zero active loans:

```sql
SELECT m.member_id, m.full_name,
       count(l.loan_id) AS active_loan_count
FROM library_lab.members AS m
LEFT JOIN library_lab.loans AS l
  ON l.member_id = m.member_id
 AND l.returned_on IS NULL
GROUP BY m.member_id, m.full_name
ORDER BY active_loan_count DESC, m.full_name;
```

The active-loan filter is in ON so members with no matching loans remain.

## 5. Return a book transactionally

A return operation should affect one active loan:

```sql
UPDATE library_lab.loans
SET returned_on = current_date
WHERE loan_id = $1
  AND returned_on IS NULL
RETURNING loan_id, book_id, member_id, returned_on;
```

In application code, check that exactly one row was returned. If zero rows were returned, the loan may not exist or may already be returned. Use a transaction if the return also updates other records or creates a required audit row.

## 6. Add an audit trail

Create a simple return audit table:

```sql
CREATE TABLE library_lab.loan_return_audit (
  audit_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  loan_id bigint NOT NULL,
  returned_on date NOT NULL,
  recorded_at timestamptz NOT NULL DEFAULT now()
);
```

A trigger can record returned loans. In a real system, define retention, access, actor identity, and tamper-resistance requirements; an ordinary table is not an immutable audit system.

## 7. Add indexes based on queries

Foreign-key columns and frequent filters may need indexes. The partial unique index already indexes active book loans. For overdue loan searches:

```sql
CREATE INDEX active_loans_due_on_idx
ON library_lab.loans (due_on)
WHERE returned_on IS NULL;
```

Check query plans and workload before adding more indexes. The unique partial index enforces an integrity rule and also supports some lookups.

## 8. Capstone tasks

Try these before opening the answer key:

1. Add an index to find a member's loan history newest first.
2. Write a query that lists every book and whether it is currently loaned.
3. Find members who have never borrowed a book.
4. Return the most recently returned loan for each member.
5. Use a transaction to create a loan and roll it back.
6. Add a notes column to loans with a safe migration plan.
7. Explain how the partial unique index prevents two active loans for one book under concurrent requests.
8. Sketch a least-privilege role that can read books and members and create/return loans.

## Answer key

1. Suggested index: `CREATE INDEX loans_member_checkout_idx ON library_lab.loans (member_id, checked_out_on DESC, loan_id DESC);`
2. `SELECT b.book_id, b.title, (l.loan_id IS NOT NULL) AS currently_loaned FROM library_lab.books b LEFT JOIN library_lab.loans l ON l.book_id = b.book_id AND l.returned_on IS NULL;`
3. Use `NOT EXISTS (SELECT 1 FROM library_lab.loans l WHERE l.member_id = m.member_id)`.
4. Use a CTE with `row_number() OVER (PARTITION BY member_id ORDER BY returned_on DESC, loan_id DESC)`, filtered to `rn = 1` and `returned_on IS NOT NULL`.
5. `BEGIN; INSERT ...; SELECT ...; ROLLBACK;`; verify the inserted loan is absent.
6. In staging first, add nullable `notes text`, deploy compatible app code, backfill if needed, verify, then add constraints only if required.
7. PostgreSQL enforces uniqueness at the database index level, so concurrent transactions cannot both commit active rows for the same book.
8. Grant database CONNECT and schema USAGE; grant SELECT on books/members and narrowly scoped required DML or execute on vetted functions for loan operations. Do not grant superuser.
9. The return audit should be written in the same transaction as the loan update; if either fails, both should roll back.

## Final project review checklist

- [ ] Primary and foreign keys exist.
- [ ] ISBN and email uniqueness is enforced.
- [ ] Date checks reject invalid ranges.
- [ ] Only one active loan per book can exist.
- [ ] Queries include deterministic ordering where needed.
- [ ] Active-loan counts include members with zero loans.
- [ ] Updates check affected row counts.
- [ ] Indexes match observed query patterns.
- [ ] Credentials are not stored in SQL files or Git.
- [ ] Backups and restore procedures are tested.
- [ ] The project is tested as an ordinary application role.

## Key takeaways

- A small relational design can enforce important business rules.
- Constraints and indexes protect correctness under concurrency.
- LEFT JOIN and NOT EXISTS answer different reporting questions.
- Migrations, roles, backups, and tests are part of a complete database application.
- Always practice in a disposable environment and verify the actual results.

## Further reading

- [Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [Indexes](https://www.postgresql.org/docs/current/indexes.html)
- [Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
- [EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
