# Chapter 002: Installing PostgreSQL and Setting Up a Lab

## Learning goals

After this chapter, you can choose a PostgreSQL installation method, start a local server, connect with `psql`, verify the server version, and create a disposable database for practice.

## 1. Pick a learning setup

Choose one path and stick with it for the first few chapters:

- **Windows:** the PostgreSQL installer from the official download page is the simplest native option. It can install the server, command-line tools, and optionally pgAdmin.
- **macOS:** use the official installer or a trusted package manager. Check the package's service instructions.
- **Linux:** use the distribution's package manager or PostgreSQL's official packages. Package names and service commands vary by distribution.
- **Docker:** useful when you already know basic containers. It starts an isolated database without installing the server directly on the host.
- **Hosted PostgreSQL:** convenient for collaboration, but it introduces networking, billing, credentials, and security settings. Use a learning project and never expose a database password.

Download PostgreSQL only from the [official PostgreSQL downloads page](https://www.postgresql.org/download/). Versions and installer steps change over time, so follow the instructions for your OS. Prefer a currently supported major version unless a course or project requires another one.

## 2. Important installation choices

The installer may ask for:

- **Port:** the default PostgreSQL port is `5432`. If another server already uses it, choose a free port and remember it.
- **Superuser password:** choose a unique password and store it in a password manager. A database superuser can bypass ordinary permissions.
- **Locale:** controls language and sorting behavior for some operations. The default is normally suitable for learning.
- **Components:** install the server and command-line tools. A graphical client is optional.

Do not reuse your computer login password as a database password. Do not put passwords in a public repository, shell history, screenshots, or example code.

## 3. Confirm the client is available

Open a new terminal after installation so updated PATH settings are loaded. Run:

```sh
psql --version
```

This checks the client program, not whether the server is running. A result such as `psql (PostgreSQL) 17.x` means the client was found. Your exact version can differ.

On Windows, if `psql` is not recognized, try the SQL Shell (psql) shortcut installed with PostgreSQL, or add the installation's `bin` directory to PATH. On macOS/Linux, check the installer or package manager's PATH setup.

## 4. Connect to the server

A connection identifies a host, port, database, and user. With a local server and default port, a common command is:

```sh
psql -h localhost -p 5432 -U postgres -d postgres
```

- `-h localhost`: connect to the same computer.
- `-p 5432`: use the port.
- `-U postgres`: use the database role named `postgres`.
- `-d postgres`: connect to the database named `postgres`.

The client may ask for the password. Type it carefully; password input often displays no characters. If your installer created a different user, substitute that name.

Inside `psql`, try:

```sql
SELECT version();
SELECT current_database(), current_user;
```

Leave `psql` with the meta-command `\q`. A **psql meta-command** begins with a backslash and is interpreted by the client; it is not SQL sent to the server.

Useful psql commands:

| Command | Purpose |
| --- | --- |
| `\l` | List databases |
| `\conninfo` | Show current connection details |
| `\dt` | List tables visible in the current search path |
| `\du` | List roles |
| `\?` | Help for psql commands |
| `\h SELECT` | SQL help for a command |
| `\q` | Quit |

## 5. Create a practice database

Connect as an administrator, then make a database dedicated to learning:

```sql
CREATE DATABASE postgres_learning;
```

Connect to it from `psql`:

```text
\connect postgres_learning
```

Confirm:

```sql
SELECT current_database();
```

Expected value: `postgres_learning`.

You can also connect directly:

```sh
psql -h localhost -p 5432 -U postgres -d postgres_learning
```

Use this disposable database for experiments. Do not practice destructive commands on a work or production database.

## 6. Docker option (optional)

If Docker is already installed, this command starts a disposable PostgreSQL container:

```sh
docker run --name pg-learning \
  -e POSTGRES_PASSWORD=change_this_local_password \
  -e POSTGRES_DB=postgres_learning \
  -p 5432:5432 \
  -d postgres:17
```

Replace the example password with a private local value. A container's data may disappear if you remove the container without a volume. For a persistent lab, add a named volume and learn Docker volume backup/cleanup first. Choose a supported image tag rather than relying on `latest` for repeatable lessons.

Connect from another terminal:

```sh
psql -h localhost -p 5432 -U postgres -d postgres_learning
```

Stop and restart:

```sh
docker stop pg-learning
docker start pg-learning
```

Remove the container only when you no longer need its data:

```sh
docker rm -f pg-learning
```

The last command deletes the container. If its data is not stored in a volume, it deletes that data too.

## 7. Common connection problems

### “Connection refused”

The server may be stopped, listening on another port, or blocked by a local firewall. Check the service status using your OS's service manager and confirm the configured port.

### “Password authentication failed”

Check the username, password, and database host. A successful login to a different role does not mean this role's password is correct. Do not weaken authentication rules to make a local lab work.

### “Database does not exist”

The server connection may work, but the requested database name is wrong. List databases with `\l` or connect to the default `postgres` database.

### “psql is not recognized”

The client is missing or its directory is not on PATH. Reopen the terminal after installation or use the full executable path / installed shortcut.

### Port already in use

Another PostgreSQL instance or application may already use port 5432. Either connect to that intended server or configure the lab to use a different port. Never assume two servers on the same computer are the same cluster.

## Exercises

1. Run `psql --version`. Does this prove the database server is running? Explain.
2. In the connection command, what do `-h`, `-p`, `-U`, and `-d` mean?
3. Connect to the server and run `SELECT current_database(), current_user;`.
4. Create `postgres_learning`, connect to it, then verify its name.
5. Which psql command lists databases? Which command exits psql?
6. A terminal says “connection refused.” Give two likely causes and one safe check for each.
7. Why is `postgres_learning` a safer place to experiment than a production database?

## Challenges

### Challenge A: Make a setup note

Write down your OS, PostgreSQL server version, psql version, host, port, practice database, and the command you use to connect. Do not write down the password.

### Challenge B: Reconnect from a fresh terminal

Quit psql, open a new terminal, and reconnect directly to `postgres_learning`. Run `SELECT now();` to confirm the session works.

### Challenge C: Compare server and client

If you have both Docker and a native installation, check their versions separately. Explain why `psql --version` can differ from `SELECT version();`.

## Answer key

1. No. It only proves the client executable is installed and runnable. The server can still be stopped or unreachable.
2. They specify host, port, user, and database, respectively.
3. The returned values identify the database and role used by that connection; exact names depend on setup.
4. `CREATE DATABASE postgres_learning;`, then `\connect postgres_learning`; `SELECT current_database();` should return `postgres_learning`.
5. `\l` lists databases; `\q` exits psql.
6. The server may be stopped (check its service/container status), or the host/port may be wrong (verify configuration and connection parameters). A firewall can also block access.
7. A practice database contains disposable data and reduces the risk of damaging important records.
8. **Challenge A:** Any note containing the requested non-secret connection details is valid. Never include credentials.
9. **Challenge B:** A successful connection and a timestamp from `SELECT now();` show that the client reached a running server.
10. **Challenge C:** `psql --version` reports the client binary. `SELECT version();` reports the server handling the connection. They can be installed or run from different versions.

## Key takeaways

- Install from the official PostgreSQL source and use a currently supported version.
- Client availability and server availability are different checks.
- A connection identifies a host, port, role, and database.
- Keep a separate disposable database for learning.
- Treat database passwords and destructive commands carefully.

## Further reading

- [PostgreSQL downloads](https://www.postgresql.org/download/)
- [PostgreSQL installation overview](https://www.postgresql.org/docs/current/installation.html)
- [psql reference](https://www.postgresql.org/docs/current/app-psql.html)
- [CREATE DATABASE reference](https://www.postgresql.org/docs/current/sql-createdatabase.html)
