# Chapter 032: Application Integration with Node.js

## Learning goals

You will connect a Node.js application to PostgreSQL with the `pg` package, use parameterized queries, manage a connection pool, handle transactions, and keep secrets out of source code.

## 1. Install the driver

In a Node.js project:

```sh
npm install pg
```

Use a supported Node.js release and a maintained driver version. Check the package's official documentation for current APIs.

## 2. Configure a connection safely

A connection string looks like:

```text
postgresql://app_user:password@localhost:5432/postgres_learning
```

Do not commit a real connection string. Use environment variables or a secret manager:

```text
DATABASE_URL=postgresql://app_user:replace-me@localhost:5432/postgres_learning
```

Add local environment files containing secrets to `.gitignore`. In production, inject secrets through the deployment platform's secret configuration.

## 3. Use a connection pool

```js
import pg from 'pg';

const { Pool } = pg;

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10,
  idleTimeoutMillis: 30_000,
  connectionTimeoutMillis: 2_000,
});

const result = await pool.query(
  'SELECT product_id, product_name, unit_price FROM shop.products WHERE active = $1 ORDER BY product_id',
  [true],
);

console.log(result.rows);
```

A pool reuses connections instead of opening a new TCP connection for every request. Tune the pool size with the total connection budget across all application instances; a pool of 10 on 20 replicas can create up to 200 connections.

## 4. Parameterized queries

Use placeholders for data values:

```js
const result = await pool.query(
  'SELECT customer_id, full_name FROM shop.customers WHERE email = $1',
  [email],
);
```

Never create SQL like:

```js
// Unsafe: user input changes SQL syntax.
const sql = `SELECT * FROM shop.customers WHERE email = '${email}'`;
```

Parameters protect values from being interpreted as SQL and let the driver handle types. They do not parameterize table or column names. For dynamic identifiers, use a strict allowlist and a correct identifier-quoting utility.

## 5. Handle errors and close the pool

```js
try {
  const result = await pool.query('SELECT now() AS server_time');
  console.log(result.rows[0]);
} catch (error) {
  console.error('Database request failed:', error.message);
  throw error;
} finally {
  await pool.end();
}
```

In a long-running web server, create one pool during application startup and close it during graceful shutdown, not after every HTTP request.

Do not log passwords, full connection strings, or sensitive query parameters. Return safe errors to clients and keep detailed diagnostics in protected logs.

## 6. Transactions need one checked-out client

A transaction belongs to one connection. Do not use separate `pool.query()` calls for BEGIN and later statements; they may use different connections.

```js
const client = await pool.connect();

try {
  await client.query('BEGIN');

  const debit = await client.query(
    'UPDATE practice.accounts SET balance = balance - $1 WHERE account_id = $2 AND balance >= $1 RETURNING balance',
    [25, 1],
  );

  if (debit.rowCount !== 1) {
    throw new Error('Debit was not applied');
  }

  const credit = await client.query(
    'UPDATE practice.accounts SET balance = balance + $1 WHERE account_id = $2 RETURNING balance',
    [25, 2],
  );

  if (credit.rowCount !== 1) {
    throw new Error('Credit was not applied');
  }

  await client.query('COMMIT');
} catch (error) {
  await client.query('ROLLBACK');
  throw error;
} finally {
  client.release();
}
```

Production money logic needs additional safeguards such as authorization, valid account checks, transaction isolation, idempotency, and appropriate numeric types. This is an educational pattern, not a complete payment system.

## 7. Data types and result handling

The driver maps PostgreSQL results into JavaScript values. Some PostgreSQL types, including large integers and exact decimals, may be returned as strings to avoid precision loss. Do not parse exact numeric money values into JavaScript floating-point numbers without understanding the precision risk.

Use schema validation at the application boundary and database constraints for shared integrity.

## 8. Operational habits

- Use a least-privilege database role.
- Set connection timeouts and pool limits.
- Handle pool errors and graceful shutdown.
- Use migrations instead of ad hoc production schema edits.
- Monitor connection counts, query latency, and errors.
- Never expose credentials in logs or Git.

## Exercises

1. Install the `pg` package in a practice Node project.
2. Write a parameterized query that looks up a customer by email.
3. Why should BEGIN and COMMIT use the same checked-out client?
4. Why can a large bigint be unsafe as a JavaScript Number?
5. What is the danger of creating one new connection per request?
6. Where should a production DATABASE_URL be stored?
7. Can a placeholder such as $1 represent a table name?

## Challenges

### Challenge A: Product endpoint query

Write a function that accepts a Boolean active flag and returns matching products ordered by ID using a parameterized query.

### Challenge B: Pool shutdown

Add startup/shutdown handling so the pool closes after the server stops accepting requests.

### Challenge C: Transaction rollback test

Cause the second statement in a practice transaction to fail, catch the error, and verify that the first statement rolled back too.

## Answer key

1. `npm install pg`.
2. `pool.query('SELECT customer_id, full_name FROM shop.customers WHERE email = $1', [email])`.
3. PostgreSQL transactions are connection-scoped; another pool connection would not be inside the same transaction.
4. JavaScript Number cannot exactly represent every large integer; use a safe representation such as a string or BigInt-aware approach.
5. It creates connection overhead and can exhaust PostgreSQL's connection limit under load.
6. In the deployment platform's secret manager/environment configuration, not committed source code.
7. No. $1 is for a data value, not an SQL identifier.
8. **Challenge A:** `const result = await pool.query('SELECT product_id, product_name FROM shop.products WHERE active = $1 ORDER BY product_id', [active]); return result.rows;`
9. **Challenge B:** Stop accepting traffic, wait for in-flight work, then call `await pool.end()` from the app's shutdown hook.
10. **Challenge C:** The error handler rolls back on the same checked-out client; verify the row changed by the first statement has its original value.

## Key takeaways

- Use a maintained driver and a connection pool.
- Parameterize every data value.
- Keep a transaction on one checked-out connection.
- Treat connection strings and credentials as secrets.
- Preserve precision when mapping PostgreSQL numeric values into JavaScript.

## Further reading

- [node-postgres documentation](https://node-postgres.com/)
- [node-postgres Pool API](https://node-postgres.com/apis/pool)
- [node-postgres Transactions](https://node-postgres.com/features/transactions)
- [PostgreSQL Client Connection](https://www.postgresql.org/docs/current/libpq-connect.html)
