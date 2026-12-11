# 28. Packages and modular PL/SQL

A package groups related PL/SQL types, constants, exceptions, procedures, and functions. Its **specification** is the public interface; its **body** contains implementations and private helpers. Packages make related operations easier to discover and can keep internal details private.

```sql
CREATE OR REPLACE PACKAGE product_api AS
  PROCEDURE set_price(p_product_id IN NUMBER, p_price IN NUMBER);
END product_api;
/

CREATE OR REPLACE PACKAGE BODY product_api AS
  PROCEDURE set_price(p_product_id IN NUMBER, p_price IN NUMBER) IS
  BEGIN
    IF p_price < 0 THEN
      RAISE_APPLICATION_ERROR(-20010, 'Price cannot be negative');
    END IF;
    UPDATE products SET price = p_price WHERE product_id = p_product_id;
    IF SQL%ROWCOUNT = 0 THEN
      RAISE_APPLICATION_ERROR(-20011, 'Product not found');
    END IF;
  END set_price;
END product_api;
/
```

Call a public routine with `product_api.set_price(101, 12.50);` from PL/SQL. Grant `EXECUTE` on the package to callers instead of granting broad direct table access when that fits your security model. A package may use definer’s rights or invoker’s rights; understand `AUTHID` and privilege resolution before deploying security-sensitive code.

Package state can persist for the life of a session. This is useful for some workloads but can surprise connection pools if code assumes a fresh session. Prefer explicit inputs and outputs over hidden mutable state unless there is a clear reason.

## Practice

1. **Exercise:** Which package section declares a public procedure signature?
2. **Challenge:** Why might an application get `EXECUTE` on a package rather than direct `UPDATE` on a table?

### Answers

1. The package specification.
2. The package can validate input and centralize permitted operations, while the application receives only the access it needs.

### Further reading

- [Oracle PL/SQL: Packages](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/plsql-packages.html)
