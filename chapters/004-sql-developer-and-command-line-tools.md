# 4. SQL Developer and command-line tools

A database client is a program that connects to Oracle and sends statements. Oracle SQL Developer provides a graphical worksheet, object browser, and result grid. SQLcl is a command-line client useful for scripting and repeatable tasks. You can use either; the SQL you learn is mostly the same, although clients have their own commands and display options.

## Run a first query

In a SQL worksheet or SQLcl session, try:

```sql
SELECT 'Hello, Oracle' AS message FROM dual;
```

The SQL statement ends with a semicolon in many tools. In SQL*Plus-style tools, `/` on a line by itself can execute the current PL/SQL block or stored program after it has been entered. Client commands such as `CONNECT`, `SET`, or `SPOOL` are not ordinary SQL statements; their exact behavior depends on the client.

## Read results carefully

A result grid shows rows and columns returned by a query. An empty grid is not necessarily an error: the query may be valid but match no rows. Error messages include an Oracle error code, often beginning with `ORA-`; copy the full code and message when troubleshooting. Use `DESC table_name` in compatible command-line tools, or inspect the object browser, to learn a table’s columns.

## Helpful habits

- Save useful queries as `.sql` files and use clear names.
- Keep development scripts separate from passwords and secrets.
- Format multi-line SQL so clauses are easy to find.
- Use a read-only query before changing rows.
- Verify which connection is active before running a statement.

Example script:

```sql
SELECT employee_id, last_name
FROM employees
WHERE department_id = 10
ORDER BY last_name;
```

## Practice

1. **Exercise:** Run the greeting query and describe its two output columns/values.
2. **Challenge:** A query shows zero rows without an error. Give two possible explanations.

### Answers

1. It returns one column named `MESSAGE` with one row containing `Hello, Oracle`.
2. The filter may match no records, or the table may currently be empty. Also verify the connection/schema if you expected data.

### Further reading

- [Oracle SQL Developer documentation](https://docs.oracle.com/en/database/oracle/sql-developer/)
- [Oracle SQLcl documentation](https://docs.oracle.com/en/database/oracle/sqlcl/)
