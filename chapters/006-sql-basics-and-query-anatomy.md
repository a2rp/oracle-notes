# 6. SQL basics and query anatomy

SQL is a declarative language: describe the result you need, and Oracle’s optimizer chooses an execution plan. A basic query has a `SELECT` list and a `FROM` source. Clauses such as `WHERE`, `GROUP BY`, `HAVING`, and `ORDER BY` add filtering, grouping, and presentation.

```sql
SELECT product_name, price * 1.10 AS price_with_tax
FROM products
WHERE price >= 5
ORDER BY price_with_tax DESC;
```

The select list can name columns, expressions, or aliases. `AS` makes an expression easier to read. The `FROM` clause names the table or view. `WHERE` filters rows before grouping. `ORDER BY` sorts the final result; without it, row order is not guaranteed.

SQL keywords are conventionally written in uppercase and identifiers in lowercase here for readability; Oracle does not require this style. Text literals use single quotes: `'Pen'`. A semicolon terminates a SQL statement in many clients. Comments can be written with `--` for one line or `/* ... */` for a block.

## A useful way to debug

Build a query gradually: first select a few columns, then add one filter, then add sorting. If a query fails, check spelling, commas, quotes, table names, and the complete Oracle error message. Avoid `SELECT *` in long-lived application queries because it returns unnecessary columns and can make code sensitive to schema changes. It is useful for quick inspection in a lab.

## Practice

1. **Exercise:** Select only `product_name` from `products`.
2. **Challenge:** Add a calculated column that shows the price after a 10% increase and label it `new_price`.

### Answers

1. `SELECT product_name FROM products;`
2. `SELECT product_name, price * 1.10 AS new_price FROM products;`

### Further reading

- [Oracle SQL Language Reference: SELECT](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/SELECT.html)
