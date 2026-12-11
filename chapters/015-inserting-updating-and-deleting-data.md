# 15. Inserting, updating, and deleting data

DML changes rows. `INSERT` adds rows, `UPDATE` changes matching rows, and `DELETE` removes matching rows. Name columns explicitly so the statement remains understandable if the table changes.

```sql
INSERT INTO products (product_id, product_name, price)
VALUES (201, 'Desk lamp', 24.99);

UPDATE products
SET price = 22.99
WHERE product_id = 201;

DELETE FROM products
WHERE product_id = 201;
```

The `WHERE` clause matters: without it, `UPDATE` changes every row and `DELETE` removes every row. Before a change, preview the target set with a `SELECT` using the same predicate. Check the affected-row count, then `COMMIT` to keep the changes or `ROLLBACK` to undo uncommitted changes.

Oracle supports multi-row insert patterns, `INSERT ... SELECT`, and `MERGE` for conditional insert/update logic. For example, `INSERT INTO archive_products (...) SELECT ... FROM products WHERE ...` copies rows selected by a query. Match columns carefully and test against a lab table first.

Do not concatenate untrusted user input into SQL text in applications. Use bind parameters in the client library; binds protect values from being interpreted as SQL and can improve statement reuse.

## A safer update workflow

```sql
SELECT product_id, price
FROM products
WHERE product_id = 201;

UPDATE products SET price = 22.99 WHERE product_id = 201;
-- Verify the result, then COMMIT or ROLLBACK.
```

## Practice

1. **Exercise:** Add a product `202`, `Mug`, priced at `8.50`.
2. **Challenge:** Write an update that raises prices by 5% only for products below 10.

### Answers

1. `INSERT INTO products (product_id, product_name, price) VALUES (202, 'Mug', 8.50);`
2. `UPDATE products SET price = price * 1.05 WHERE price < 10;` Preview the predicate and affected rows before committing.

### Further reading

- [Oracle SQL Language Reference: INSERT](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/INSERT.html)
- [Oracle SQL Language Reference: UPDATE](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/UPDATE.html)
- [Oracle SQL Language Reference: DELETE](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/DELETE.html)
