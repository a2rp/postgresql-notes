# Chapter 031: Extensions and Contrib Modules

## Learning goals

You will learn what a PostgreSQL extension packages, inspect installed extensions, enable a trusted extension in a learning database, and understand why production extension changes need review.

## 1. What is an extension?

An extension bundles related database objects such as functions, operators, types, index support, and metadata into a manageable unit. PostgreSQL itself includes extension infrastructure, while individual extensions may be supplied with the server distribution or installed separately.

The `contrib` directory contains additional modules maintained alongside PostgreSQL, but a module still may need to be installed by the operating system package before a database administrator can create it.

## 2. List and inspect extensions

In psql:

```text
\dx
```

Query catalogs:

```sql
SELECT name, default_version, installed_version
FROM pg_available_extensions
ORDER BY name;
```

- `pg_available_extensions` shows extensions available to the server installation.
- `pg_extension` / `\dx` show extensions installed in the current database.

An extension installed in one database is not automatically installed in every other database.

## 3. Enable an extension

In a disposable learning database, an administrator may run:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;
```

The extension makes its objects available in the database. The required privilege and installation process depend on the extension and server configuration. On a managed service, the provider controls which extensions are available.

## 4. Common extensions

Examples include:

- `pg_trgm`: trigram similarity and index support for fuzzy text matching.
- `btree_gist`: GiST support for common scalar equality operators, often used with exclusion constraints.
- `citext`: case-insensitive text type.
- `uuid-ossp`: UUID generation functions (availability varies; PostgreSQL also has built-in UUID support functions in newer releases).
- `postgis`: spatial types and operations, provided separately and commonly used for geographic data.

Choose an extension by a specific requirement. Check its documentation, supported PostgreSQL versions, licensing, security posture, and provider availability.

## 5. Extension version management

Inspect installed version and update path:

```sql
SELECT extname, extversion
FROM pg_extension
ORDER BY extname;
```

Updating an extension may change functions, types, or behavior. Review release notes and test migrations before running `ALTER EXTENSION ... UPDATE` in production.

Do not drop an extension casually: other objects may depend on its types or functions. Review dependencies and backups.

## 6. Security and operational considerations

Extensions execute code inside the PostgreSQL server process and can have significant privileges. Use extensions from trusted sources, keep them updated, and restrict who can install them. A public database should not allow arbitrary users to install server-side code.

On managed databases, follow the provider's allowlist and upgrade process.

## Exercises

1. What objects can an extension package?
2. Does installing an extension in one database install it in every database?
3. What is the difference between available and installed extensions?
4. Why should extension upgrades be tested before production?
5. Name one common use for pg_trgm or btree_gist.
6. Why is arbitrary extension installation a security concern?
7. How do you list extensions in psql?

## Challenges

### Challenge A: Inspect your environment

Run `\dx` and query `pg_available_extensions`. Record one available extension and whether it is installed.

### Challenge B: Try an extension in a lab

If permitted, enable `btree_gist` in the learning database and use it with the room booking exclusion constraint from Chapter 028. If unavailable, document the provider or OS-package limitation.

### Challenge C: Plan an upgrade

Write a checklist for upgrading an extension: verify version support, dependencies, backups, staging tests, downtime/lock behavior, and rollback strategy.

## Answer key

1. Functions, operators, types, index support, and related database objects.
2. No. Extension installation is per database.
3. Available means server files/package support it; installed means it has been created in the current database.
4. An upgrade can change behavior or object definitions and may affect dependent applications.
5. pg_trgm supports trigram similarity/search; btree_gist supports B-tree-like operators in GiST indexes/exclusion constraints.
6. Extensions run within the database server and may expose powerful code or vulnerabilities.
7. `\dx`.
8. **Challenge A:** Results depend on server packages and version. A valid note identifies an available extension and installed status.
9. **Challenge B:** If the extension is installed and privileges allow, `CREATE EXTENSION btree_gist;` enables the required operator support. Otherwise ask an administrator/provider rather than bypassing controls.
10. **Challenge C:** Verify compatibility, review change notes and dependent objects, take a recoverable backup, test in staging, schedule deployment, monitor, and document rollback.

## Key takeaways

- Extensions add packaged capabilities to a database.
- Availability is server-level; installation is database-specific.
- Review source, privileges, versions, and dependencies before changes.
- Provider-managed PostgreSQL may limit extensions.
- Test upgrades and retain a recovery path.

## Further reading

- [Extension Overview](https://www.postgresql.org/docs/current/extend-extensions.html)
- [Available Extensions](https://www.postgresql.org/docs/current/view-pg-available-extensions.html)
- [CREATE EXTENSION](https://www.postgresql.org/docs/current/sql-createextension.html)
- [PostgreSQL Contrib Modules](https://www.postgresql.org/docs/current/contrib.html)
