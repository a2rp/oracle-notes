# 8. SELECT, WHERE, and ORDER BY

`SELECT` chooses the columns or expressions to return. `WHERE` keeps only rows that satisfy a condition. `ORDER BY` sorts the returned rows. This combination is the everyday foundation of SQL.

```sql
SELECT product_id, product_name, price
FROM products
WHERE price < 10
ORDER BY price ASC, product_name ASC;
```

`ASC` means ascending and is the default; `DESC` means descending. Sorting by more than one expression uses the next expression to break ties. If a report must be repeatable, include a unique tie-breaker such as the primary key.

Oracle supports row limiting with `FETCH FIRST` in modern versions:

```sql
SELECT product_name, price
FROM products
ORDER BY price DESC, product_id
FETCH FIRST 5 ROWS ONLY;
```

Always specify an `ORDER BY` when “top five” must mean the five highest priced items. Without sorting, Oracle has no obligation to return rows in a particular order. For older database releases, row-limiting syntax may differ; use documentation matching your version.

A `WHERE` condition can combine comparisons with `AND`, `OR`, and `NOT`. Parentheses make intent clear, especially when mixing `AND` and `OR`:

```sql
WHERE price < 10 AND (product_name LIKE 'P%' OR product_id = 101)
```

## Practice

1. **Exercise:** List products costing at least 5, cheapest first.
2. **Challenge:** Return the two most expensive products, with ties broken by product ID.

### Answers

1. `SELECT product_name, price FROM products WHERE price >= 5 ORDER BY price ASC;`
2. `SELECT product_name, price FROM products ORDER BY price DESC, product_id FETCH FIRST 2 ROWS ONLY;`

### Further reading

- [Oracle SQL Language Reference: SELECT](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/SELECT.html)
- [Oracle SQL Language Reference: row limiting clause](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/SELECT.html#GUID-AB0DC67A-7E35-4B49-8B7D-9E7B1F5A3D50)
