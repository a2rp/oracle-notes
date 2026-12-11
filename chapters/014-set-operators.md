# 14. Set operators

Set operators combine the results of two compatible queries. `UNION` combines results and removes duplicate rows. `UNION ALL` keeps duplicates and is often faster when duplicates are acceptable. `INTERSECT` returns rows present in both results. `MINUS` returns rows from the first result that are absent from the second.

```sql
SELECT email FROM customers
UNION
SELECT contact_email FROM suppliers;
```

Both queries must return the same number of columns in corresponding positions, and the data types must be compatible. Column names in the result come from the first query. If you need a specific final order, place one `ORDER BY` at the end:

```sql
SELECT email AS address FROM customers
UNION ALL
SELECT contact_email FROM suppliers
ORDER BY address;
```

Parentheses may be needed to make precedence clear when combining several set operators. Do not depend on accidental row order. Use `UNION ALL` for a simple append when de-duplication is not required; `UNION` must compare rows to remove duplicates.

Set operators differ from joins. A join places columns from related rows side by side. A union stacks compatible rows vertically. Choose based on the shape of the answer you need.

## Practice

1. **Exercise:** Combine customer and supplier emails while keeping duplicates.
2. **Challenge:** Return product IDs found in both `featured_products` and `products_on_sale`.

### Answers

1. `SELECT email AS address FROM customers UNION ALL SELECT contact_email FROM suppliers;`
2. `SELECT product_id FROM featured_products INTERSECT SELECT product_id FROM products_on_sale;`

### Further reading

- [Oracle SQL Language Reference: Set Operators](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/The-UNION-ALL-INTERSECT-MINUS-Operators.html)
