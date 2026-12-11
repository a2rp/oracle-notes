# 27. Procedures and functions

A procedure is a named PL/SQL program that performs an action. A function returns a value and can often be used in expressions, subject to SQL/PLSQL restrictions. Parameters can use `IN` (read-only input), `OUT` (returned value), or `IN OUT` (input and output); `IN` is the default.

```sql
CREATE OR REPLACE PROCEDURE apply_discount (
  p_product_id IN products.product_id%TYPE,
  p_percent    IN NUMBER
) AS
BEGIN
  IF p_percent < 0 OR p_percent > 100 THEN
    RAISE_APPLICATION_ERROR(-20002, 'Discount must be from 0 to 100');
  END IF;

  UPDATE products
  SET price = price * (1 - p_percent / 100)
  WHERE product_id = p_product_id;

  IF SQL%ROWCOUNT = 0 THEN
    RAISE_APPLICATION_ERROR(-20003, 'Product not found');
  END IF;
END;
/
```

Compile the program, inspect compilation errors in the client or `USER_ERRORS`, then test it in a disposable schema. This example intentionally does not commit; transaction ownership should be clear to its caller.

Functions should avoid surprising side effects, especially when called from SQL. A function used in a SQL expression should generally calculate and return a value rather than commit transactions or change unrelated data. Prefer descriptive names and parameter types anchored with `%TYPE` where useful.

## Practice

1. **Exercise:** What does `SQL%ROWCOUNT` tell you after an `UPDATE`?
2. **Challenge:** Add an `OUT` parameter that returns the number of updated rows.

### Answers

1. The number of rows affected by the most recent implicit SQL statement in the current PL/SQL scope.
2. Add `p_rows OUT NUMBER` to the signature and assign `p_rows := SQL%ROWCOUNT;` immediately after the update.

### Further reading

- [Oracle PL/SQL: Procedures and Functions](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/plsql-subprograms.html)
