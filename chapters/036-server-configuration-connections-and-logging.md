# Chapter 036: Server Configuration, Connections, and Logging

## Learning goals

You will inspect important PostgreSQL settings, understand connection authentication, learn safe connection planning, and enable useful logging concepts without blindly copying production settings.

## 1. Inspect configuration

Check active values:

```sql
SHOW port;
SHOW max_connections;
SHOW shared_buffers;
SHOW work_mem;
SHOW log_min_duration_statement;
SHOW TimeZone;
```

Inspect whether a setting can be changed dynamically and where it came from:

```sql
SELECT name, setting, unit, context, source
FROM pg_settings
WHERE name IN ('port', 'max_connections', 'shared_buffers', 'work_mem')
ORDER BY name;
```

Some settings require a server restart; others can be reloaded or changed per session/database/role. The `context` and PostgreSQL documentation explain the scope. Do not change memory settings by copying values from another machine.

## 2. Configuration files and reloads

PostgreSQL configuration commonly includes `postgresql.conf`, `pg_hba.conf`, and `pg_ident.conf`, though paths and management differ by package/provider.

A setting may be reloaded with:

```sql
SELECT pg_reload_conf();
```

A reload does not apply settings that require a restart. Managed services may provide a console or parameter group instead of direct file access.

## 3. Authentication and pg_hba.conf

`pg_hba.conf` controls which clients can connect, to which databases and roles, from what addresses, and with which authentication method. Rules are evaluated in order; the first matching rule applies.

Prefer secure password authentication such as SCRAM when supported and configured. Avoid trust authentication on networks or for accounts with privileges. Restrict network exposure and use TLS where connections cross untrusted networks.

Do not paste a full pg_hba.conf from the internet; rules must match the server's network and security model.

## 4. Connection budgeting

Each client connection consumes server resources. `max_connections` is not a target pool size. Use connection pooling in applications and account for all application instances, admin sessions, monitoring, and background workers.

For many application servers, PgBouncer or provider pooling can reduce backend connections. Pool mode affects transaction and session features; verify compatibility for prepared statements, temporary tables, and session settings.

## 5. Memory settings

`work_mem` applies per sort/hash operation, not once per server. A single query may use several such operations, and many concurrent queries multiply usage. Raising it globally without estimating concurrency can exhaust memory.

`shared_buffers` is a major shared memory setting whose appropriate value depends on OS cache, RAM, workload, and platform. Follow current tuning guidance and measure.

## 6. Logging concepts

Useful logging can help diagnose slow queries, failed connections, checkpoints, and operational events. Settings include:

- `log_destination`, `logging_collector`
- `log_min_duration_statement`
- `log_connections`, `log_disconnections`
- `log_line_prefix`

Logging every query can create high volume and expose sensitive values. Set retention, restrict log access, and avoid logging secrets or personal data. Use monitoring and sampling appropriate to workload.

## 7. Set a role/database-specific setting

Some parameters can be set for one role or database:

```sql
ALTER ROLE app_user SET statement_timeout = '5s';
ALTER DATABASE postgres_learning SET TimeZone = 'UTC';
```

These settings take effect on new sessions (or after reconnect, depending on scope). Test with the actual role. Use statement_timeout thoughtfully; it can cancel legitimate long reports.

## 8. Operational change process

Before changing server configuration:

1. Identify the setting's scope and restart requirement.
2. Record current value and source.
3. Review official docs for this server version.
4. Estimate memory and connection impact.
5. Test in staging with representative workload.
6. Apply during a planned window if restart is needed.
7. Monitor errors, latency, memory, and logs.
8. Document a rollback value.

## Exercises

1. How can you inspect a setting and its context?
2. Why should max_connections not equal the sum of theoretical app threads without planning?
3. Why can a high work_mem value multiply memory consumption?
4. What does pg_hba.conf control?
5. Why is trust authentication risky?
6. What is the downside of logging every statement?
7. Does pg_reload_conf restart the server?

## Challenges

### Challenge A: Inspect settings

Query pg_settings for port and max_connections and explain their contexts and sources.

### Challenge B: Connection budget

Estimate maximum backend connections for 4 app instances, each with pool max 12, plus 10 monitoring/admin/background sessions.

### Challenge C: Logging policy

Propose a safe slow-query logging policy that avoids logging every fast query and protects sensitive data. Verify exact setting behavior in your server version.

## Answer key

1. Use pg_settings columns such as setting, unit, context, and source, or SHOW.
2. PostgreSQL has finite memory and process resources; account for all replicas and auxiliary connections.
3. It is per sort/hash operation and can be used by many operations in many concurrent queries.
4. It determines allowed client/database/user/address/authentication combinations.
5. It may allow unauthenticated access for matching clients.
6. High disk/log volume, overhead, and sensitive-value exposure.
7. No. It reloads reloadable configuration; restart-required settings remain pending.
8. **Challenge A:** Values depend on instance configuration; context/source helps tell whether a setting is postmaster, reload, user, or database scoped.
9. **Challenge B:** 4 × 12 + 10 = 58 potential backend connections, before other connections. This estimate should remain under the server/provider budget.
10. **Challenge C:** A duration threshold can capture slow statements, with restricted log access, retention, and redaction/parameter policies as applicable.

## Key takeaways

- Inspect settings before changing them.
- Connection pools and a realistic connection budget matter.
- Memory settings may multiply across operations and sessions.
- pg_hba.conf is an ordered access-control configuration.
- Logging must balance diagnostics, volume, and privacy.

## Further reading

- [Server Configuration](https://www.postgresql.org/docs/current/runtime-config.html)
- [Connections and Authentication](https://www.postgresql.org/docs/current/client-authentication.html)
- [The pg_hba.conf File](https://www.postgresql.org/docs/current/auth-pg-hba-conf.html)
- [Logging Configuration](https://www.postgresql.org/docs/current/runtime-config-logging.html)
- [Connection Pooling](https://www.postgresql.org/docs/current/runtime-config-connection.html)
