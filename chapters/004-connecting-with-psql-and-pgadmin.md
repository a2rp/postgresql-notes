# Chapter 004: Connecting with psql and pgAdmin

## Learning goals

This chapter teaches two common ways to work with PostgreSQL: the `psql` terminal client and pgAdmin. You will connect to a database, run queries, inspect results, use help, and keep SQL commands separate from client commands.

## 1. What is a database client?

A client is a program that connects to the PostgreSQL server and sends SQL. The server performs the work and returns results or errors. Common clients include:

- **psql:** PostgreSQL's interactive terminal client. It is fast, scriptable, and available on servers.
- **pgAdmin:** a graphical administration and query tool. It is useful when you prefer menus and a visual browser.
- **Application clients:** database drivers used by Node.js, Python, Java, and other programs.

The same SQL is processed by the server regardless of which client sends it. Some commands, such as psql's `\dt`, belong only to psql and are not SQL.

## 2. Connecting with psql

General form:

```sh
psql -h HOST -p PORT -U USER -d DATABASE
```

Local example:

```sh
psql -h localhost -p 5432 -U postgres -d postgres_learning
```

The client may prompt for a password. Do not put passwords directly in the command, because commands can be saved in shell history or visible to other processes.

You can use a PostgreSQL connection URI in tools that support it:

```text
postgresql://USER@HOST:PORT/DATABASE
```

Do not publish a real URI containing a password. Treat it as a secret and use environment variables or a secrets manager for applications.

## 3. Your first interactive session

Once connected, the prompt typically shows the database name and a marker. Run SQL statements ending with a semicolon:

```sql
SELECT current_database();
SELECT current_user;
SELECT now();
```

The semicolon tells psql the SQL statement is complete. Multi-line SQL is fine:

```sql
SELECT
  current_database() AS database_name,
  current_user AS role_name,
  now() AS connected_at;
```

Use psql commands for client help and navigation:

```text
\conninfo
\l
\dn
\dt
\d practice.greetings
\h SELECT
\?
\q
```

Remember: psql meta-commands usually do not end with a semicolon. They are interpreted by psql rather than sent to the server.

## 4. Editing and rerunning queries

In psql, the `\e` command opens the current query buffer in a text editor configured by the environment. If this is inconvenient, type or paste queries directly. Up-arrow recalls previous commands in an interactive terminal.

For repeatable work, save SQL in a file, for example `setup.sql`:

```sql
CREATE SCHEMA IF NOT EXISTS practice;

CREATE TABLE IF NOT EXISTS practice.todo_items (
  item_id integer PRIMARY KEY,
  title text NOT NULL,
  is_done boolean NOT NULL DEFAULT false
);
```

Run it from a shell:

```sh
psql -h localhost -U postgres -d postgres_learning -f setup.sql
```

The file is ordinary SQL. Do not place psql-only commands in a SQL file that will be run by another client unless that tool supports them.

## 5. Using pgAdmin

The exact interface can change between pgAdmin releases, but the basic workflow is:

1. Install pgAdmin from its official source if it was not included with PostgreSQL.
2. Register or add a server connection.
3. Enter a display name, host, port, maintenance database, username, and password as prompted.
4. Connect and expand the server tree to view databases and schemas.
5. Select your learning database and open the Query Tool.
6. Type SQL in the editor, select a statement if needed, and run it.
7. Read the result grid and the messages/error panel.

A saved server entry stores connection settings. If pgAdmin offers to save a password, only enable that on a trusted, private computer and follow your security policy. Do not save production credentials in an unprotected profile.

## 6. Reading results and errors

A result grid shows rows and columns returned by a query. A status message may say how many rows were affected. An error usually includes a message and location.

When you see an error:

1. Read the first error line carefully.
2. Check spelling, commas, quotes, and semicolons.
3. Confirm you connected to the intended database.
4. Use `\d schema.table` or pgAdmin's object browser to inspect structure.
5. Fix the query and rerun it.

Errors are useful feedback. Do not repeatedly run a destructive statement without understanding what it affects.

## 7. A safe workflow for learning

- Start in `postgres_learning`, not a production database.
- Run read-only `SELECT` statements before changing data.
- Before `UPDATE` or `DELETE`, preview the rows with the same `WHERE` condition using `SELECT`.
- Use transactions for changes you need to review; see the transactions chapter later.
- Keep scripts in version control, but keep passwords and private connection strings out of the repository.
- Confirm the active database and user when something looks unexpected.

## Exercises

1. Connect to `postgres_learning` with psql and run `\conninfo`.
2. Run a query that returns the database name and current role in one row.
3. Which command exits psql? Which command lists schemas?
4. Is `\dt` SQL? Why or why not?
5. Save a SQL file containing `SELECT current_date;` and run it with psql's `-f` option.
6. In pgAdmin, locate the Query Tool and run `SELECT 2 + 3 AS sum;`.
7. A query returns an error that relation `orders` does not exist. List three things you would check.

## Challenges

### Challenge A: Make a reusable check script

Create `connection_check.sql` with queries for `current_database()`, `current_user`, `current_schema()`, and `version()`. Run it using `psql -f`.

### Challenge B: Use both clients

Run `SELECT current_timestamp;` in psql and pgAdmin. Compare the result format. The exact timestamp will differ because time passes.

### Challenge C: Diagnose a deliberate typo

Run `SELEC 1;`, read the error, correct it to `SELECT 1;`, and explain why checking the active connection is still important even after syntax is fixed.

## Answer key

1. `\conninfo` reports the connection details known to psql.
2. `SELECT current_database() AS db, current_user AS role;`
3. `\q` exits psql; `\dn` lists schemas.
4. No. It is a psql meta-command interpreted by the client.
5. Put `SELECT current_date;` in the file, then run `psql -h localhost -U postgres -d postgres_learning -f connection_check.sql` (use the correct filename).
6. Expected numeric result: `5`.
7. Check the database, schema/search path, and exact table name; also check whether the table was created and whether the role can see it.
8. **Challenge A:** A valid script includes four independent SELECT statements and prints the expected connection metadata. The version string depends on the server.
9. **Challenge B:** Both clients send SQL to the server, but may display timestamps differently. The server time is not expected to be identical when executed at different moments.
10. **Challenge C:** The server reports a syntax error near the misspelled keyword. Correcting syntax does not guarantee the query is aimed at the intended database, so verify `current_database()` and `current_user`.

## Key takeaways

- psql and pgAdmin are clients; PostgreSQL server executes SQL.
- psql backslash commands are client commands, not SQL.
- Use semicolons for SQL statements and save repeatable SQL in script files.
- Verify database, role, and schema before changing data.
- Keep credentials out of source files and public repositories.

## Further reading

- [psql reference](https://www.postgresql.org/docs/current/app-psql.html)
- [pgAdmin documentation](https://www.pgadmin.org/docs/)
- [PostgreSQL connection URIs](https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-CONNSTRING)
