# 23. PL/SQL fundamentals

PL/SQL combines SQL with procedural features such as variables, conditions, loops, and exceptions. A PL/SQL block has an optional declaration section, a required executable section, and an optional exception section.

```sql
DECLARE
  v_message VARCHAR2(50) := 'Hello from PL/SQL';
BEGIN
  DBMS_OUTPUT.PUT_LINE(v_message);
EXCEPTION
  WHEN OTHERS THEN
    RAISE;
END;
/
```

Run the block in a client that displays `DBMS_OUTPUT`; in SQL Developer, enable its DBMS Output panel for the active connection. `/` is a command used by SQL*Plus-style clients to submit the block; it is not part of the PL/SQL language itself.

Variables have types. Prefer anchoring a variable to a table column with `%TYPE` so it stays aligned with that column:

```sql
DECLARE
  v_name customers.full_name%TYPE;
BEGIN
  SELECT full_name INTO v_name
  FROM customers
  WHERE customer_id = 1;
  DBMS_OUTPUT.PUT_LINE(v_name);
END;
/
```

`SELECT ... INTO` expects exactly one row. Zero rows raises `NO_DATA_FOUND`; multiple rows raises `TOO_MANY_ROWS`. Handle those cases when they are expected. Do not use `WHEN OTHERS THEN NULL`; it hides failures. If you cannot handle an error meaningfully, re-raise it.

PL/SQL can run SQL statements directly. Query results used by a block need an `INTO` target (or a cursor). Bind values rather than assembling SQL strings when working from an application.

## Practice

1. **Exercise:** Declare a `NUMBER` variable, set it to 7, and print it.
2. **Challenge:** What happens if the customer query returns no rows?

### Answers

1. `DECLARE v_value NUMBER := 7; BEGIN DBMS_OUTPUT.PUT_LINE(v_value); END; /`
2. PL/SQL raises `NO_DATA_FOUND`. Catch it if “not found” is an expected outcome, or let it propagate when it indicates an error.

### Further reading

- [Oracle PL/SQL Language Reference](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/)
- [Oracle PL/SQL error handling](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/plsql-error-handling.html)
