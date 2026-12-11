# 13. Subqueries and common table expressions

A subquery is a query nested inside another SQL statement. It can return a single value, a list of values, or rows used as a data source. A scalar subquery returns at most one value; if it returns more than one row, Oracle raises an error.

```sql
SELECT product_name, price
FROM products
WHERE price > (SELECT AVG(price) FROM products);
```

This compares each product with the average price. Use `EXISTS` when the question is whether a matching row exists; it avoids accidentally multiplying outer rows:

```sql
SELECT c.customer_id, c.full_name
FROM customers c
WHERE EXISTS (
  SELECT 1 FROM orders o
  WHERE o.customer_id = c.customer_id
);
```

A correlated subquery refers to a row in the outer query. The optimizer may transform queries, so do not assume it physically executes the inner query once per row. `IN` is useful for a list, but NULLs require care: `NOT IN` can produce surprising results if its subquery returns NULL. `NOT EXISTS` is often clearer for anti-match logic.

A common table expression (CTE), introduced with `WITH`, names a query for use by the main statement. It can improve readability and can be recursive for hierarchical problems:

```sql
WITH expensive_products AS (
  SELECT product_id, product_name, price
  FROM products
  WHERE price >= 20
)
SELECT product_name, price
FROM expensive_products
ORDER BY price DESC;
```

A CTE is not automatically a stored or materialized result; Oracle decides the execution strategy. Use it to structure logic, then inspect performance when needed.

## Practice

1. **Exercise:** Find products priced above the table average.
2. **Challenge:** Find customers who have at least one order.

### Answers

1. Use the scalar subquery at the start of this chapter.
2. Use the `EXISTS` query above.

### Further reading

- [Oracle SQL Language Reference: Subqueries](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/Using-Subqueries.html)
- [Oracle SELECT and WITH clause](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/SELECT.html)
