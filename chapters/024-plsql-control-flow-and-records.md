# 24. PL/SQL control flow and records

PL/SQL provides `IF`, `CASE`, and loops. An `IF` runs a block when a Boolean condition is true:

```sql
IF v_total >= 100 THEN
  DBMS_OUTPUT.PUT_LINE('Large order');
ELSIF v_total >= 25 THEN
  DBMS_OUTPUT.PUT_LINE('Regular order');
ELSE
  DBMS_OUTPUT.PUT_LINE('Small order');
END IF;
```

A `CASE` statement is useful when choosing among several known alternatives. Loops include basic `LOOP ... EXIT WHEN`, `WHILE`, and numeric `FOR` loops. A numeric `FOR` loop manages its counter automatically:

```sql
FOR i IN 1 .. 3 LOOP
  DBMS_OUTPUT.PUT_LINE('Round ' || i);
END LOOP;
```

Use loops only when procedural steps are needed. A single SQL statement is usually clearer and more efficient for set-based data work than fetching rows one at a time and looping over them.

A record groups related fields. `%ROWTYPE` creates a record matching a table row:

```sql
DECLARE
  v_customer customers%ROWTYPE;
BEGIN
  SELECT * INTO v_customer
  FROM customers
  WHERE customer_id = 1;
  DBMS_OUTPUT.PUT_LINE(v_customer.full_name);
END;
/
```

This `SELECT * INTO` still requires exactly one row. A custom record can group fields from different sources. Be cautious when adding columns to tables if code depends on the row structure; compile and test dependent programs after schema changes.

## Practice

1. **Exercise:** Print `Pass` when `v_score` is at least 50; otherwise print `Try again`.
2. **Challenge:** Print numbers 1 through 5 using a numeric `FOR` loop.

### Answers

1. `IF v_score >= 50 THEN DBMS_OUTPUT.PUT_LINE('Pass'); ELSE DBMS_OUTPUT.PUT_LINE('Try again'); END IF;`
2. `FOR i IN 1 .. 5 LOOP DBMS_OUTPUT.PUT_LINE(i); END LOOP;`

### Further reading

- [Oracle PL/SQL: Conditional and sequential control](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/conditional-selection-statements.html)
- [Oracle PL/SQL: Records](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/plsql-records.html)
