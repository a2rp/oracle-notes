# 26. Exception handling

Exceptions signal that a PL/SQL operation did not complete normally. Oracle-defined exceptions include `NO_DATA_FOUND`, `TOO_MANY_ROWS`, and `ZERO_DIVIDE`. Handle an exception where you can take a safe, meaningful action; otherwise let it propagate so the caller can respond.

```sql
DECLARE
  v_price products.price%TYPE;
BEGIN
  SELECT price INTO v_price
  FROM products
  WHERE product_id = 99999;
  DBMS_OUTPUT.PUT_LINE(v_price);
EXCEPTION
  WHEN NO_DATA_FOUND THEN
    DBMS_OUTPUT.PUT_LINE('Product was not found');
END;
/
```

You can declare and raise an application-specific exception. For a stable error contract, `RAISE_APPLICATION_ERROR` raises an Oracle error in the permitted application error range:

```sql
IF v_quantity <= 0 THEN
  RAISE_APPLICATION_ERROR(-20001, 'Quantity must be positive');
END IF;
```

`WHEN OTHERS` catches all exceptions not caught earlier. Use it only for logging, cleanup, or translation when you preserve the failure—typically by re-raising. Swallowing errors can make an application report success when data was not saved. Avoid exposing stack traces or sensitive database details to end users; log the details securely and show a safe message.

A transaction decision is separate from exception handling. Decide whether to roll back in the routine or let the caller own the transaction, and document that contract. Nested routines that commit unexpectedly make larger operations difficult to manage.

## Practice

1. **Exercise:** Which exception often occurs when `SELECT ... INTO` returns no rows?
2. **Challenge:** Why is an empty `WHEN OTHERS THEN NULL` handler dangerous?

### Answers

1. `NO_DATA_FOUND`.
2. It hides the failure and allows the caller to continue as if the operation succeeded. Log/handle deliberately or re-raise.

### Further reading

- [Oracle PL/SQL: Exception handlers](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/exception-handler.html)
- [Oracle PL/SQL: RAISE_APPLICATION_ERROR](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/raising-exceptions-explicitly.html)
