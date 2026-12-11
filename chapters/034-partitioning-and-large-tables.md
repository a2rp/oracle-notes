# 34. Partitioning and large tables

Partitioning divides one logical table or index into smaller physical pieces while applications can continue to query the table as a whole. Common strategies include range partitioning by date, list partitioning by category, and hash partitioning to distribute rows. Exact capabilities depend on Oracle release and deployment configuration.

```sql
CREATE TABLE sales (
  sale_id NUMBER,
  sale_date DATE NOT NULL,
  amount NUMBER(12,2)
)
PARTITION BY RANGE (sale_date) (
  PARTITION sales_2026_q1 VALUES LESS THAN (DATE '2026-04-01'),
  PARTITION sales_future VALUES LESS THAN (MAXVALUE)
);
```

When a query filters by the partition key, **partition pruning** can let Oracle skip irrelevant partitions. A predicate such as `sale_date >= DATE '2026-01-01' AND sale_date < DATE '2026-04-01'` communicates a range clearly. Partitioning is not a substitute for good queries or indexing; partition maintenance introduces operational work and should match real data volume and retention needs.

Plan for boundaries, future partitions, indexes, statistics, and archive/purge behavior. Test inserts that fall on boundary dates. For production, involve the DBA and verify product/version support and operational constraints before changing a large table.

## Practice

1. **Exercise:** Which partitioning key suits monthly sales retention: `sale_date` or `amount`?
2. **Challenge:** Why use a half-open date interval ending before April 1 instead of formatting the date column to text?

### Answers

1. `sale_date` naturally supports time-based partitioning and retention.
2. A half-open range is clear and can support pruning/index access; applying a formatting function to every row obscures the range and can inhibit efficient access.

### Further reading

- [Oracle Database VLDB and Partitioning Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/vldbg/)
