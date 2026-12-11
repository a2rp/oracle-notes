# 12. Joins and relationships

A join combines rows from tables. An inner join keeps matching rows; a left outer join keeps every left-side row and adds matching right-side values when present. Use explicit join syntax so the relationship is easy to inspect.

```sql
SELECT c.customer_id, c.full_name, o.order_id, o.order_date
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
ORDER BY c.customer_id, o.order_date;
```

Aliases (`c`, `o`) make long queries shorter. Qualify a column such as `customer_id` when more than one joined table has that name. Without a join condition, a Cartesian product pairs every row on one side with every row on the other, often creating far more results than intended.

To include customers who have never ordered, use a left join:

```sql
SELECT c.customer_id, c.full_name, o.order_id
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id;
```

To find only customers with no matching order, test a right-side key that is non-NULL for every real order:

```sql
WHERE o.order_id IS NULL
```

Be careful with conditions on the right table. Putting `o.status = 'OPEN'` in `WHERE` removes unmatched rows, which can make the outer join behave like an inner join. Put it in the `ON` clause when you want all customers plus any open orders.

Many-to-many relationships use a bridge table. `order_items` can connect orders and products while storing relationship facts such as quantity and the price at purchase time.

## Practice

1. **Exercise:** List all customers and their orders, including customers without orders.
2. **Challenge:** Return only customers with no orders.

### Answers

1. Use the `LEFT JOIN` query above.
2. `SELECT c.customer_id, c.full_name FROM customers c LEFT JOIN orders o ON o.customer_id = c.customer_id WHERE o.order_id IS NULL;`

### Further reading

- [Oracle SQL Language Reference: Joins](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/Joins.html)
