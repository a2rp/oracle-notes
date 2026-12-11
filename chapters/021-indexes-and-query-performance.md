# 21. Indexes and query performance

An index is a database structure that can help locate rows without scanning an entire table. A primary key or unique constraint commonly has an associated index, depending on existing structures. A conventional B-tree index can help equality and range searches, joins, and ordered access in suitable cases.

```sql
CREATE INDEX orders_customer_date_ix
ON orders (customer_id, order_date);
```

Column order matters for a multi-column index. The index above is naturally useful for predicates beginning with `customer_id`, and may help a query filtering by customer and date. It is not automatically useful for every query that mentions `order_date` alone.

Indexes consume storage and add work to inserts, updates, and deletes. Too many indexes can slow writes. A query may still choose a full table scan when many rows match or the table is small; that can be the best plan. Do not create indexes by guesswork. Measure representative queries, inspect execution plans and runtime statistics, and consider data distribution and bind values.

A function on an indexed column can prevent ordinary index use in some plans. Prefer a sargable range predicate, for example `created_at >= DATE '2026-01-01' AND created_at < DATE '2026-02-01'`, rather than applying `TO_CHAR` to every row. Function-based indexes are an option for deliberate use cases, but require maintenance and testing.

## Practice

1. **Exercise:** Suggest an index for frequent searches by `orders.customer_id` and date range.
2. **Challenge:** Why can adding an index make inserts slower?

### Answers

1. One possible index is `(customer_id, order_date)`, after checking workload and existing indexes.
2. Oracle must maintain the index entry as rows are inserted, consuming CPU and I/O in addition to table work.

### Further reading

- [Oracle Database Concepts: Indexes](https://docs.oracle.com/en/database/oracle/oracle-database/23/cncpt/indexes-and-index-organized-tables.html)
- [Oracle Database SQL Tuning Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/tgsql/)
