# 3. Installation and environment setup

You need an Oracle database service and a client tool to practice. A database service stores and processes data; a client sends SQL and displays results. You can install a supported local edition, use a disposable container or virtual machine where supported, or connect to a managed learning database. Choose a release that your computer and learning environment support, and use that release’s official installation guide. Product names, download choices, and setup steps change over time.

## Connection details

A connection normally needs a host, port, service name, username, and password. A local lab might use `localhost` as its host, but the service name depends on how that database was installed. Do not assume a service name from someone else’s screenshot. Get the exact value from the installation output or administrator.

Keep credentials out of source files, screenshots, and public repositories. Create a practice account with only the permissions needed for exercises. Do not use an administrator account for routine SQL learning.

## First connection checklist

1. Confirm the database service is running.
2. Install a compatible client, such as Oracle SQL Developer or SQLcl.
3. Create a connection using the supplied host, port, and service name.
4. Test the connection, then run a harmless query such as `SELECT 1 FROM dual;`.
5. Record the database version and client version so examples can be compared accurately.

`DUAL` is a special one-row table commonly used for expressions when a regular table is not needed:

```sql
SELECT 2 + 3 AS result FROM dual;
```

Expected result: `5`.

## Troubleshooting basics

A connection refusal can mean the service is stopped or the host/port is wrong. An authentication error usually means the username or password is wrong, the account is locked, or the connection targets a different service. A SQL syntax error means the server received the request but could not parse it. Read the full error, identify which layer failed, and change one thing at a time.

## Practice

1. **Exercise:** List the five connection details you should obtain before connecting.
2. **Challenge:** If `SELECT 1 FROM dual;` works but `SELECT * FROM students;` fails with “table or view does not exist,” what should you check?

### Answers

1. Host, port, service name, username, and password (or the approved authentication method).
2. Check that the table exists, that you are connected to the intended schema/service, and that your account has permission. The successful `DUAL` query shows the connection itself is working.

### Further reading

- [Oracle Database installation guides](https://docs.oracle.com/en/database/oracle/oracle-database/)
- [Oracle Database Free](https://www.oracle.com/database/free/)
