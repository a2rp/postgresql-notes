# Chapter 041: Security and Secure Operations

## Learning goals

You will apply least privilege, protect connections and secrets, prevent SQL injection, use encryption and backups thoughtfully, and create a practical security checklist.

## 1. Use least privilege

Do not run an application as the PostgreSQL superuser. Separate roles for:

- Object ownership and migrations.
- Application read/write access.
- Reporting/read-only access.
- Operations and monitoring.

Grant only required database, schema, table, sequence, and function privileges. Recheck inherited role memberships and default privileges after migrations.

## 2. Protect credentials

- Store passwords in a secret manager or protected environment configuration.
- Never commit credentials, private connection strings, or production dumps.
- Rotate credentials when exposed and review access logs.
- Avoid sharing one login across unrelated services.
- Use short-lived credentials where the platform supports them.

A public repository is visible to anyone. Removing a secret in a later commit does not erase it from Git history or clones; rotate it immediately and follow incident procedures.

## 3. Prevent SQL injection

Bind user values as parameters:

```sql
SELECT customer_id, full_name
FROM shop.customers
WHERE email = $1;
```

In application drivers, pass the value separately. Do not interpolate user input into SQL text. For dynamic identifiers, use a strict allowlist and correct identifier quoting; placeholders cannot stand in for table/column names.

Parameterization also improves type handling and clarity.

## 4. Secure network access

- Restrict the database listener to required network interfaces.
- Use firewall/security-group rules to allow only trusted application and admin networks.
- Use TLS for traffic crossing untrusted networks and verify certificates where supported.
- Configure pg_hba.conf with secure authentication methods and narrow address ranges.
- Avoid exposing PostgreSQL directly to the public internet.

TLS protects data in transit; it does not replace authentication, authorization, or application security.

## 5. Protect data at rest and in backups

Use provider or operating-system encryption for storage and backups when required. Limit who can download backups. Test restore permissions and protect the restored environment too; a restored database can contain production secrets and personal data.

Classify data, collect only what the application needs, set retention rules, and mask or anonymize sensitive values in development.

## 6. Keep software and extensions maintained

Track PostgreSQL and extension versions, apply security updates through a tested process, and review release notes. Extensions are server-side code and require trust and privilege review.

Limit administrative access and use separate named accounts. Audit privileged actions according to organizational policy.

## 7. Application and database defenses

- Validate inputs for user experience; use database constraints for shared integrity.
- Use transactions for multi-step changes.
- Set reasonable statement and connection timeouts.
- Protect logs from secrets and personal data.
- Use RLS only with a trusted identity model and test bypass cases.
- Monitor failed logins, privilege changes, unusual access, and connection saturation.
- Maintain backups, point-in-time recovery, and incident runbooks.

No single setting makes a database secure. Security is a set of controls across application, server, network, identities, and operations.

## Exercises

1. Why should application accounts not be superusers?
2. How does parameterization reduce SQL injection risk?
3. What should you do if a database password is committed publicly?
4. Does TLS grant table permissions?
5. Why are development database dumps sensitive?
6. Name three network controls for PostgreSQL.
7. Why should RLS be tested with non-owner roles?

## Challenges

### Challenge A: Review a connection

Inspect a sample database connection configuration and list secrets, overly broad network access, and excessive privileges that should be corrected.

### Challenge B: Replace unsafe SQL

Rewrite a string-concatenated customer lookup as a parameterized query in your chosen language.

### Challenge C: Security checklist

Create a deployment checklist covering roles, secrets, TLS, network rules, backups, monitoring, updates, and RLS if used.

## Answer key

1. A compromised application would gain instance-wide administrative powers and could bypass protections.
2. The database driver sends values separately from SQL syntax, so user input cannot become executable SQL syntax.
3. Treat it as compromised: revoke/rotate it immediately, inspect access, remove it from active history where appropriate, and follow incident response.
4. No. TLS encrypts transport; grants determine database authorization.
5. They may contain real customer or business data and credentials/configuration information.
6. Private networking, firewall/security-group restrictions, narrow listener binding, TLS, and pg_hba rules are examples.
7. Owners and bypass roles can ignore RLS, so testing only as an admin can falsely suggest policies work.
8. **Challenge A:** Identify secrets in files/logs, wildcard public ingress, superuser app roles, and unchecked certificate validation; propose secret management, least privilege, restricted network, and TLS verification.
9. **Challenge B:** Use a placeholder such as `pool.query('... WHERE email = $1', [email])`.
10. **Challenge C:** Include named limited roles, secret injection, TLS verification, network allowlists, tested backup/restore, alerts, patching, and adversarial RLS tests.

## Key takeaways

- Apply least privilege across roles and objects.
- Store secrets outside source control and rotate exposed credentials.
- Parameterize values to prevent SQL injection.
- Restrict network access and use TLS appropriately.
- Treat backups, logs, extensions, and restored environments as security-sensitive.

## Further reading

- [PostgreSQL Security](https://www.postgresql.org/docs/current/runtime-config-connection.html)
- [Client Authentication](https://www.postgresql.org/docs/current/client-authentication.html)
- [Privileges](https://www.postgresql.org/docs/current/ddl-priv.html)
- [Row Security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [PostgreSQL Security Information](https://www.postgresql.org/support/security/)
