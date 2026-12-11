# 43. Application integration and drivers

An application uses a database driver to open connections, send SQL, bind values, fetch rows, and manage transactions. Common Oracle options include JDBC for Java, `python-oracledb` for Python, and `node-oracledb` for Node.js. APIs and supported features change by driver version and database release, so use the driver’s current official guide.

A safe Python-style pattern is:

```python
with connection.cursor() as cursor:
    cursor.execute(
        "select customer_id, full_name from customers where email = :email",
        email=email_value,
    )
    row = cursor.fetchone()
```

The value is bound separately from the SQL text. Avoid string formatting such as `f"... WHERE email = '{email_value}'"`; it creates injection risks and type/quoting bugs. Reuse connections through a bounded connection pool in server applications rather than opening a new connection for every request. Close cursors and connections reliably, and set timeouts and pool limits intentionally.

Make transaction ownership explicit: decide when the application commits or rolls back. Handle network interruptions where a commit’s outcome may be uncertain; design retry logic to avoid duplicate business actions. Store credentials in approved secret storage, use TLS as required, and do not log passwords or sensitive query values.

## Practice

1. **Exercise:** What protects the `email` value in the example from being treated as SQL syntax?
2. **Challenge:** Why might a web application use a connection pool?

### Answers

1. The driver bind parameter `:email` passes the value separately from the SQL statement.
2. Pooling reuses a controlled number of connections, reducing setup overhead and limiting database connection pressure.

### Further reading

- [Oracle JDBC Developer’s Guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/jjdbc/)
- [python-oracledb documentation](https://python-oracledb.readthedocs.io/en/stable/)
- [node-oracledb documentation](https://node-oracledb.readthedocs.io/en/latest/)
