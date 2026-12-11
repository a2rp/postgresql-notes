# Chapter 040: Import, Export, and Foreign Data Wrappers

## Learning goals

You will load and export CSV data, compare server-side COPY with psql's \copy, validate imports safely, and understand foreign tables and FDWs.

## 1. COPY and client-side \copy

PostgreSQL's SQL `COPY` reads or writes files from the server's point of view. Server file access is restricted and often requires elevated privileges.

psql's `\copy` is a client meta-command: the client reads/writes the local file and streams data to the server. This is often easier for a local import.

Create a small CSV file named `products.csv`:

```csv
product_name,unit_price,active
Notebook,120.00,true
Pen set,85.50,true
```

Use psql:

```text
\copy practice.import_products(product_name, unit_price, active) FROM 'products.csv' WITH (FORMAT csv, HEADER true)
```

The target table must already exist and column order/types must match.

## 2. Create a staging table first

Import untrusted or messy files into a staging table, often with text columns:

```sql
CREATE TABLE practice.import_products (
  product_name text,
  unit_price numeric(10, 2),
  active boolean
);
```

Then validate data before moving it into the final constrained table:

```sql
SELECT *
FROM practice.import_products
WHERE product_name IS NULL
   OR unit_price < 0;
```

A stricter final insert can use explicit column names and return inserted rows. Handle malformed CSV, encoding, delimiters, and headers intentionally.

## 3. Export data

In psql, export a query result to a client-side CSV:

```text
\copy (SELECT product_id, product_name, unit_price FROM shop.products ORDER BY product_id) TO 'products_export.csv' WITH (FORMAT csv, HEADER true)
```

CSV exports can contain private or regulated information. Secure the destination and avoid committing exports to a public Git repository.

## 4. COPY options and NULLs

COPY supports options such as FORMAT, HEADER, DELIMITER, QUOTE, ESCAPE, ENCODING, and NULL behavior. CSV quoting rules matter for commas, line breaks, and quote characters inside fields.

Use documented options for the server version and inspect a small sample export before processing a large file.

## 5. Large loads and error handling

For large imports:

- Load into staging.
- Validate counts, duplicates, types, and foreign keys.
- Use transactions where practical.
- Consider disabling/rebuilding indexes only with a measured plan and maintenance window.
- Record source file and load time for auditability.
- Verify row counts and reject/error handling.

PostgreSQL versions and client tools have evolving support for error-tolerant COPY options; check the current documentation instead of assuming a feature exists on every server.

## 6. Foreign data wrappers

A **foreign data wrapper (FDW)** lets PostgreSQL access data outside the local database through foreign servers and foreign tables. `postgres_fdw` can query another PostgreSQL server.

Conceptual setup (requires privileges and remote credentials):

```sql
CREATE EXTENSION postgres_fdw;
CREATE SERVER remote_db
  FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host 'db.example.test', dbname 'analytics', port '5432');

CREATE USER MAPPING FOR CURRENT_USER
  SERVER remote_db
  OPTIONS (user 'readonly_user', password 'store-secret-securely');

IMPORT FOREIGN SCHEMA public
  LIMIT TO (events)
  FROM SERVER remote_db
  INTO practice;
```

This is a shape example only. Do not place real passwords in committed SQL. Use secure user mappings and service-specific secret procedures. Network access, TLS, privileges, and provider policies matter.

A foreign table is not a local copy. Remote latency, availability, permissions, and transaction behavior affect queries. Push filters and select only needed rows where possible.

## 7. Import/export checklist

- Confirm source and target database.
- Back up important target data.
- Use a staging table for uncertain input.
- Specify columns and CSV options.
- Validate row count and constraints.
- Protect exported files.
- Do not commit credentials or sensitive datasets.
- Test FDW connectivity and remote least-privilege access.

## Exercises

1. What is the difference between server-side COPY and psql \copy?
2. Why is a staging table useful?
3. Which psql form exports a SELECT query to CSV?
4. Why should you specify target columns?
5. What is a foreign table?
6. What risks arise when an FDW points to a remote server?
7. Why should CSV exports be handled as sensitive data?

## Challenges

### Challenge A: CSV round trip

Create a practice table, export a few rows with \copy, truncate only that disposable table, and import the CSV again. Compare row counts.

### Challenge B: Validate staging rows

Import a file into text staging columns. Write queries to detect blank names, invalid price text, and duplicate identifiers before final insertion.

### Challenge C: FDW design review

Sketch a read-only postgres_fdw connection and list the remote role permissions, TLS/network controls, and secret handling required.

## Answer key

1. COPY accesses files from the server host; psql \copy accesses local files through the client and streams data.
2. It isolates raw input so you can inspect and validate before constraints or production tables are affected.
3. `\copy (SELECT ... ) TO 'file.csv' WITH (FORMAT csv, HEADER true)`.
4. It prevents accidental reliance on physical column order and makes imports resilient to schema changes.
5. A local table-like definition whose data is fetched from an external server/source through an FDW.
6. Network failure/latency, remote permissions, credentials, transaction semantics, and data exposure.
7. They may contain personal or confidential records and can be accidentally published.
8. **Challenge A:** Export with header, reimport into the same column list, and verify counts and values; use only disposable data.
9. **Challenge B:** Use staging types as text, check blank strings and regex/cast validity, group by identifiers for duplicates, then insert cleaned rows.
10. **Challenge C:** Remote user should be read-only and limited to required schema/table; use encrypted network access, controlled secret storage, and monitored connectivity.

## Key takeaways

- psql \copy reads local files; SQL COPY accesses server-side files.
- Validate uncertain data in staging before loading final tables.
- Explicitly list columns and CSV options.
- FDWs access remote data; they do not eliminate network/security concerns.
- Treat exports and credentials as sensitive.

## Further reading

- [COPY](https://www.postgresql.org/docs/current/sql-copy.html)
- [psql \copy](https://www.postgresql.org/docs/current/app-psql.html)
- [Foreign Data](https://www.postgresql.org/docs/current/ddl-foreign-data.html)
- [postgres_fdw](https://www.postgresql.org/docs/current/postgres-fdw.html)
