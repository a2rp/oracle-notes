# 9. Operators and conditionals

Operators build expressions and filters. Comparison operators include `=`, `<>` (not equal), `>`, `<`, `>=`, and `<=`. `BETWEEN` checks an inclusive range, `IN` checks membership in a list, and `LIKE` matches a text pattern. In a `LIKE` pattern, `%` matches any number of characters and `_` matches one character. `%` and `_` are wildcards; use Oracle’s `ESCAPE` clause if you need to match them literally.

```sql
SELECT product_name, price
FROM products
WHERE price BETWEEN 2 AND 10
  AND product_name LIKE 'N%';
```

This returns products priced from 2 through 10 whose names begin with N. `IN` can make several equality checks easier to read:

```sql
WHERE product_id IN (101, 102, 105)
```

Combine predicates with `AND`, `OR`, and `NOT`. `AND` binds more tightly than `OR`, so use parentheses to state the intended logic instead of relying on memory:

```sql
WHERE (price < 5 OR product_name LIKE 'P%')
  AND product_id <> 999
```

NULL makes logic three-valued: true, false, or unknown. For example, `price = NULL` is not true; use `price IS NULL`. A `WHERE` clause keeps only rows for which the full condition is true.

Oracle’s `CASE` expression returns a value based on conditions:

```sql
SELECT product_name,
       CASE WHEN price >= 20 THEN 'Premium' ELSE 'Standard' END AS price_group
FROM products;
```

`CASE` is an expression and can appear in a select list or other expression context.

## Practice

1. **Exercise:** Find products with IDs 101 or 102.
2. **Challenge:** Label each product `Low` when price is below 5 and `Regular` otherwise.

### Answers

1. `SELECT * FROM products WHERE product_id IN (101, 102);`
2. `SELECT product_name, CASE WHEN price < 5 THEN 'Low' ELSE 'Regular' END AS price_band FROM products;`

### Further reading

- [Oracle SQL Language Reference: Conditions](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/Conditions.html)
- [Oracle SQL Language Reference: CASE expressions](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/CASE-Expressions.html)
