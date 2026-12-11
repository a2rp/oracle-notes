# 30. Dynamic SQL and SQL injection safety

Static SQL is checked when a PL/SQL program is compiled and should be preferred when the statement is known in advance. Dynamic SQL constructs a statement at runtime, for example when a table or optional filter truly varies.

```sql
DECLARE
  v_count NUMBER;
BEGIN
  EXECUTE IMMEDIATE
    'SELECT COUNT(*) FROM products WHERE price >= :min_price'
    INTO v_count
    USING 10;
  DBMS_OUTPUT.PUT_LINE(v_count);
END;
/
```

Bind values with `USING`; do not concatenate user-supplied values into SQL text. Binding keeps a value as data rather than executable SQL and usually supports statement reuse. Bind variables cannot stand in for table names, column names, or SQL keywords. If an identifier must vary, use a strict allow-list and appropriate identifier validation such as `DBMS_ASSERT`, then quote it correctly.

Unsafe example to avoid:

```text
sql := 'SELECT ... WHERE name = ''' || user_input || '''';
```

An attacker can supply text that changes the meaning of the statement. Use a bind:

```sql
EXECUTE IMMEDIATE 'SELECT ... WHERE name = :name' INTO v_result USING p_name;
```

Dynamic DDL and multi-row results may require different handling (`EXECUTE IMMEDIATE`, `OPEN FOR`, or `DBMS_SQL`). Carefully test permissions and error handling; dynamic SQL increases complexity and should solve a real need.

## Practice

1. **Exercise:** In the example, which variable is safely bound?
2. **Challenge:** Can `:table_name` be bound as a table identifier? What should you do instead?

### Answers

1. The numeric threshold `10` is bound through `USING 10`.
2. No. Bind variables represent values, not identifiers. Choose from a fixed allow-list and validate/quote the selected identifier before assembling the statement.

### Further reading

- [Oracle PL/SQL: Native Dynamic SQL](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/native-dynamic-sql.html)
- [Oracle Database PL/SQL Packages: DBMS_ASSERT](https://docs.oracle.com/en/database/oracle/oracle-database/23/arpls/DBMS_ASSERT.html)
- [Oracle SQL injection guidance](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/sql-injection.html)
