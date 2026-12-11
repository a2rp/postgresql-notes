# Chapter 003: Server Clusters, Databases, and Schemas

## Learning goals

You will learn the difference between a PostgreSQL server, a cluster, a database, a schema, and a table. You will create a schema and a table, qualify object names, and inspect where PostgreSQL looks for objects.

## 1. The layers of a PostgreSQL installation

The word **cluster** has a PostgreSQL-specific meaning. A PostgreSQL cluster is the collection of databases managed by one running server instance and stored in one data directory. It is not necessarily a group of multiple computers.

A useful hierarchy is:

```text
PostgreSQL installation
└── server instance (one cluster / data directory)
    ├── database: postgres
    │   ├── schema: public
    │   │   └── table: ...
    │   └── schema: reporting
    └── database: postgres_learning
        ├── schema: public
        └── schema: practice
```

- A **server instance** listens for client connections and manages one cluster.
- A **database** is a named container within the cluster. A session connects to one database at a time.
- A **schema** is a namespace inside a database. It groups objects and helps avoid name collisions.
- A **table** stores rows and columns inside a schema.

Objects in separate databases are isolated from one another for ordinary SQL queries. Schemas in the same database can be referenced in one query and may share database-level resources and permissions.

## 2. Why use schemas?

Schemas help organize objects by purpose or ownership:

- `public`: common default schema.
- `sales`: customer and order tables.
- `analytics`: reporting views.
- `staging`: imported data awaiting cleanup.

A schema name can also avoid collisions. Two schemas may each contain a table named `events`, such as `app.events` and `audit.events`.

Create and inspect a schema in the learning database:

```sql
CREATE SCHEMA practice;
dn
```

`CREATE SCHEMA` is SQL. `\dn` is a psql meta-command that lists schemas.

Create a table inside the new schema:

```sql
CREATE TABLE practice.greetings (
  greeting_id integer PRIMARY KEY,
  message text NOT NULL
);
```

The two-part name `practice.greetings` is schema-qualified: schema first, object second.

Add and read a sample row:

```sql
INSERT INTO practice.greetings (greeting_id, message)
VALUES (1, 'Hello from the practice schema');

SELECT greeting_id, message
FROM practice.greetings;
```

Expected row:

```text
 greeting_id |                 message
-------------+------------------------------------------
           1 | Hello from the practice schema
```

## 3. The search path

Writing `practice.greetings` makes the schema explicit. PostgreSQL also supports unqualified names, such as `SELECT * FROM greetings`. To resolve an unqualified name, PostgreSQL searches the schemas in the session's **search path**.

Inspect it:

```sql
SHOW search_path;
SELECT current_schema();
```

A typical default search path includes `"$user", public`, though configuration can differ. The first schema in the path that contains a matching object is used.

For a temporary learning session, set a path:

```sql
SET search_path TO practice, public;
SELECT * FROM greetings;
```

This setting applies only to the current session. You can always use the fully qualified name to remove ambiguity:

```sql
SELECT * FROM practice.greetings;
```

Do not assume a particular search path in application code. A qualified table name is clearer and helps avoid accidentally using an object in an unexpected schema.

## 4. Databases are separate connection targets

Create a second practice database only when you need to understand isolation between databases:

```sql
CREATE DATABASE reporting_lab;
```

Connect to it in psql:

```text
\connect reporting_lab
SELECT current_database();
```

The query returns `reporting_lab`. The table `practice.greetings` created in `postgres_learning` is not automatically available here. To use the other database, reconnect to it. Cross-database access requires additional approaches such as extensions or application logic and is not ordinary same-database SQL.

Connect back:

```text
\connect postgres_learning
```

Avoid creating many databases just to group tables. Schemas often provide a better way to group objects within one application database.

## 5. Inspecting objects with psql

Useful psql commands include:

| Command | Meaning |
| --- | --- |
| `\l` | List databases |
| `\c postgres_learning` | Connect to a database |
| `\dn` | List schemas |
| `\dt` | List tables in visible schemas |
| `\dt practice.*` | List tables in the `practice` schema |
| `\d practice.greetings` | Describe a table |
| `\conninfo` | Display connection details |

Some psql patterns and options vary by psql version; use `\?` for local help.

## 6. Names, capitalization, and safety

PostgreSQL folds unquoted identifiers to lowercase. For example:

```sql
CREATE TABLE CustomerNotes (id integer);
```

creates an object named `customernotes`. If you quote an identifier, its spelling and capitalization matter:

```sql
CREATE TABLE "CustomerNotes" (id integer);
```

You must then write `"CustomerNotes"` with the same quotes and capitalization. Prefer simple lowercase names with underscores, such as `customer_notes`, to avoid this extra complexity.

A schema is a namespace, not a security wall by itself. Permissions still matter. Do not grant broad privileges or use the superuser role for routine application connections.

## Exercises

1. Put these in order from broadest to narrowest: table, server cluster, schema, database.
2. Can one normal psql session query tables from two databases with a single ordinary `SELECT`? Explain.
3. What does `practice.greetings` mean?
4. Run `SHOW search_path;`. What schemas will PostgreSQL check for unqualified names?
5. Create `practice.notes(note_id integer, body text)` and inspect it with psql.
6. Why is `customer_notes` usually easier to work with than `"CustomerNotes"`?
7. Create schemas `sales` and `audit`. Can both contain a table called `events`?

## Challenges

### Challenge A: Organize a small app

Propose schemas for an application with customer-facing data, internal analytics, and imported CSV data. Name one object each schema might hold.

### Challenge B: Show name resolution

Create `practice.statuses` and `public.statuses` with a `label` column. Insert a different label in each. Set `search_path` in both possible orders and observe which table an unqualified `SELECT` reads.

### Challenge C: Explain connection scope

Connect to `postgres_learning`, then to `reporting_lab`. Use `current_database()` to record the change and explain what happened to the session.

## Answer key

1. Server cluster → database → schema → table.
2. No, not with ordinary same-database SQL in a normal session. Connect to one database; use an explicit cross-database mechanism when required.
3. It refers to object `greetings` in schema `practice`.
4. The exact output depends on role and database configuration. PostgreSQL searches listed schemas in order.
5. Example: `CREATE TABLE practice.notes (note_id integer, body text);`; then `\d practice.notes`.
6. Unquoted identifiers are folded to lowercase, while quoted mixed-case names must always be quoted exactly. Lowercase snake_case avoids surprises.
7. Yes. They are distinct objects: `sales.events` and `audit.events`.
8. **Challenge A sample:** `app` for customer-facing tables, `analytics` for reports/views, and `staging` for imported raw data.
9. **Challenge B:** The first schema in `search_path` that contains `statuses` wins. Reversing the path reverses the selected table. Qualified names remain unambiguous.
10. **Challenge C:** `current_database()` reports the database selected by the current connection. Reconnecting switches the session's database context; it does not merge databases.

## Key takeaways

- A PostgreSQL cluster contains databases; each database contains schemas; schemas contain tables.
- A client connection is attached to one database at a time.
- Schemas organize and namespace objects.
- Use schema-qualified names when clarity matters.
- The search path affects how unqualified names are resolved.

## Further reading

- [Schemas](https://www.postgresql.org/docs/current/ddl-schemas.html)
- [CREATE SCHEMA](https://www.postgresql.org/docs/current/sql-createschema.html)
- [CREATE DATABASE](https://www.postgresql.org/docs/current/sql-createdatabase.html)
- [psql reference](https://www.postgresql.org/docs/current/app-psql.html)
