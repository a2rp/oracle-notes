# 19. Views and materialized views

A view is a saved query presented like a table. It can simplify repeated joins and expose only the columns a user should see:

```sql
CREATE OR REPLACE VIEW customer_order_summary AS
SELECT c.customer_id, c.full_name, COUNT(o.order_id) AS order_count
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.customer_id, c.full_name;
```

Query it like a table: `SELECT * FROM customer_order_summary;`. A normal view stores its query definition, not a separate copy of every result row. Changes to underlying data are reflected when the view is queried. Some views are updatable, but joins, aggregates, and other constructs can limit DML; use `WITH CHECK OPTION` or carefully designed APIs when updates through a view are allowed.

A materialized view stores query results physically and must be refreshed according to its configuration. It can improve reporting performance for suitable workloads, at the cost of storage and refresh complexity. Refresh timing and fast-refresh eligibility depend on query design and database setup. Do not assume a materialized view is current unless its refresh policy guarantees that.

Views are not a replacement for authorization. Grant only the necessary access, and review whether view ownership and underlying object privileges fit the security design.

## Practice

1. **Exercise:** Query the view above for customers with at least one order.
2. **Challenge:** Explain the difference between a view and a materialized view.

### Answers

1. `SELECT * FROM customer_order_summary WHERE order_count >= 1;`
2. A normal view evaluates its stored query when read; a materialized view stores result data and needs refreshes, trading freshness/maintenance for possible performance.

### Further reading

- [Oracle SQL Language Reference: CREATE VIEW](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/CREATE-VIEW.html)
- [Oracle Data Warehousing Guide: Materialized Views](https://docs.oracle.com/en/database/oracle/oracle-database/23/dwhsg/basic-materialized-views.html)
