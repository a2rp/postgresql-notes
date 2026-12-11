# Chapter 030: Roles, Privileges, and Row-Level Security

## Learning goals

You will distinguish roles from users, grant least-privilege access to objects, use role membership, and understand row-level security (RLS) policies.

## 1. Roles represent identities and groups

PostgreSQL uses roles for both login identities and permission groups. A role can have LOGIN or be used only to group privileges.

Example administrator commands (run only in a disposable database or with an authorized administrator):

```sql
CREATE ROLE app_reader LOGIN PASSWORD 'replace-with-a-secret';
CREATE ROLE reporting_group NOLOGIN;
GRANT reporting_group TO app_reader;
```

Do not use these example passwords. In real systems, create credentials through a secure process and store them in a secret manager. Avoid granting SUPERUSER to application roles.

## 2. Least privilege

A role should receive only the permissions needed for its task:

```sql
GRANT CONNECT ON DATABASE postgres_learning TO app_reader;
GRANT USAGE ON SCHEMA shop TO app_reader;
GRANT SELECT ON ALL TABLES IN SCHEMA shop TO app_reader;
```

USAGE on a schema lets the role resolve objects in it; it does not itself grant SELECT on the tables. Database CONNECT, schema USAGE, and table privileges are separate layers.

Grant write permissions deliberately:

```sql
GRANT INSERT, UPDATE ON shop.orders TO order_writer;
```

Identity sequences may require separate privileges in some insert patterns; test the exact role's operation.

## 3. Default privileges

Privileges on future objects can be configured for objects created by a particular owner:

```sql
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner
IN SCHEMA shop
GRANT SELECT ON TABLES TO app_reader;
```

Default privileges apply to future objects created by that role, not retroactively to existing tables. The creator/owner and the database matter. Review grants after migrations.

## 4. Inspect access

Useful commands:

```text
\du
\dp shop.*
```

Catalog views such as `information_schema.table_privileges` can also help. Check permissions using the actual application role, not only an administrator account.

## 5. Row-Level Security

RLS controls which rows a role can see or modify:

```sql
ALTER TABLE shop.orders ENABLE ROW LEVEL SECURITY;

CREATE POLICY orders_read_own
ON shop.orders
FOR SELECT
USING (customer_id = current_setting('app.customer_id', true)::integer);
```

This is a teaching example only. A session setting such as `app.customer_id` is not trustworthy if an untrusted client can set it freely. Real identity must be established through a trusted application boundary or database role design. Never assume a user-controlled session variable proves identity.

When RLS is enabled and no policy permits an operation, access is denied by default for ordinary roles. Table owners typically bypass RLS unless FORCE ROW LEVEL SECURITY is enabled; superusers and roles with BYPASSRLS can also bypass it.

## 6. Policies and command behavior

Policies can apply to SELECT, INSERT, UPDATE, and DELETE, with `USING` to filter existing rows and `WITH CHECK` to validate new row values:

```sql
CREATE POLICY orders_insert_own
ON shop.orders
FOR INSERT
WITH CHECK (customer_id = ...);
```

For UPDATE, USING selects rows the role may target; WITH CHECK validates the resulting row. A role needs ordinary table privileges in addition to an RLS policy.

Test policies with the real role and adversarial cases: missing identity, forged settings, attempts to change ownership fields, and cross-tenant IDs.

## 7. Security checklist

- Use separate owner, migration, application, and read-only roles where practical.
- Grant privileges to groups and assign groups to login roles.
- Avoid superuser for applications.
- Audit inherited and default privileges.
- Test RLS under non-owner, non-bypass roles.
- Protect credentials and rotate them using a managed process.
- Do not expose the database server directly to untrusted networks.

## Exercises

1. What is the difference between schema USAGE and table SELECT?
2. Why should an app role not be a superuser?
3. Do default privileges change access on existing tables?
4. What is the difference between USING and WITH CHECK in RLS?
5. Which roles can bypass RLS by default or by attribute?
6. Why is a user-settable session variable not proof of identity?
7. Which role should own production tables: the app login or a dedicated owner role?

## Challenges

### Challenge A: Read-only role

In a disposable database, create a non-login group role, grant CONNECT, schema USAGE, and SELECT on shop tables, then grant group membership to a login role. Verify as that login.

### Challenge B: Test deny-by-default

Enable RLS on a disposable table with no policy and connect as a non-owner role. Observe access. Add a narrowly scoped policy and test allowed and denied rows.

### Challenge C: Threat model

Write how a multi-tenant application identifies a tenant, prevents a caller from changing tenant identity, and tests every read/write operation for cross-tenant access.

## Answer key

1. Schema USAGE permits resolving objects; table SELECT permits reading rows.
2. Superuser bypasses normal restrictions and can damage or expose the entire instance if compromised.
3. No. They affect future objects created by the specified owner.
4. USING filters existing rows available for the operation; WITH CHECK validates rows after insert/update.
5. Table owners usually bypass unless FORCE RLS applies; superusers and BYPASSRLS roles bypass.
6. The client could set another user's value, so the setting is only a claim unless a trusted layer controls it.
7. A dedicated owner/migration role should own objects; app logins should receive limited grants.
8. **Challenge A:** Run tests as the login role and confirm it can read only granted schemas/tables; no write or administrative privilege should exist.
9. **Challenge B:** With RLS enabled and no policy, ordinary roles see/modify no rows (subject to normal grants and owner/bypass rules); a policy permits only matching rows.
10. **Challenge C:** Answers vary, but identity must come from authenticated server-side context and policy tests must attempt forged tenant IDs and cross-tenant operations.

## Key takeaways

- Roles can log in or group privileges.
- Privileges layer across database, schema, and object.
- Apply least privilege and avoid superuser application accounts.
- RLS supplements table privileges and must be tested under realistic roles.
- Never trust caller-controlled tenant identity without a secure enforcement boundary.

## Further reading

- [Database Roles](https://www.postgresql.org/docs/current/user-manag.html)
- [Privileges](https://www.postgresql.org/docs/current/ddl-priv.html)
- [Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [GRANT](https://www.postgresql.org/docs/current/sql-grant.html)
