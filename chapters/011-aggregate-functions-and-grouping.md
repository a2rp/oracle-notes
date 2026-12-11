# 11. Aggregate functions and grouping

Aggregate functions summarize rows. `COUNT(*)` counts all matching rows; `COUNT(column)` skips rows where the column is NULL. `SUM`, `AVG`, `MIN`, and `MAX` summarize non-NULL values. A simple aggregate query without `GROUP BY` returns one summary row:

```sql
SELECT COUNT(*) AS product_count,
       MIN(price) AS cheapest,
       ROUND(AVG(price), 2) AS average_price
FROM products;
```

`GROUP BY` produces one output row per distinct group:

```sql
SELECT customer_id, COUNT(*) AS order_count
FROM orders
GROUP BY customer_id;
```

Every selected expression must either be aggregated or be a grouping expression. `WHERE` filters source rows before groups are calculated; `HAVING` filters groups after aggregation. For example:

```sql
SELECT customer_id, COUNT(*) AS order_count
FROM orders
WHERE order_date >= DATE '2026-01-01'
GROUP BY customer_id
HAVING COUNT(*) >= 2
ORDER BY order_count DESC;
```

Do not write `WHERE COUNT(*) >= 2`; aggregate results are not available to `WHERE`. Be explicit about NULLs: `COUNT(*)` may be larger than `COUNT(optional_column)`. Averages can also hide missing data because NULL values are ignored, so explain the reporting rule to readers.

## Practice

1. **Exercise:** Count the non-NULL customer emails.
2. **Challenge:** Show each customer with at least two orders.

### Answers

1. `SELECT COUNT(email) FROM customers;`
2. `SELECT customer_id, COUNT(*) AS order_count FROM orders GROUP BY customer_id HAVING COUNT(*) >= 2;`

### Further reading

- [Oracle aggregate functions](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/Aggregate-Functions.html)
- [Oracle SELECT and GROUP BY](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/SELECT.html)
