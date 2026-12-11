# 18. Constraints and data integrity

Constraints ask Oracle to enforce rules for every write, not just for one application screen. A `PRIMARY KEY` uniquely identifies rows and disallows NULL. A `FOREIGN KEY` requires a matching parent key (unless nullable). `NOT NULL` requires a value. `UNIQUE` prevents duplicate key values. `CHECK` requires a condition to be true or unknown; because NULL can make a check unknown, combine it with `NOT NULL` when the value is required.

```sql
CREATE TABLE order_items (
  order_id   NUMBER NOT NULL,
  line_no    NUMBER NOT NULL,
  product_id NUMBER NOT NULL,
  quantity   NUMBER(8,0) NOT NULL,
  unit_price NUMBER(10,2) NOT NULL,
  CONSTRAINT order_items_pk PRIMARY KEY (order_id, line_no),
  CONSTRAINT order_items_order_fk FOREIGN KEY (order_id) REFERENCES orders(order_id),
  CONSTRAINT order_items_product_fk FOREIGN KEY (product_id) REFERENCES products(product_id),
  CONSTRAINT order_items_qty_ck CHECK (quantity > 0),
  CONSTRAINT order_items_price_ck CHECK (unit_price >= 0)
);
```

Named constraints make errors and maintenance easier to understand. A foreign key can prevent deleting a parent row that still has children; deliberate cascade behavior must be designed carefully. Constraints may be enabled, disabled, validated, or deferred in particular situations; changing them affects data integrity and should be treated as a controlled schema change.

## Practice

1. **Exercise:** Require `email` to be unique and non-NULL on `customers`.
2. **Challenge:** Explain why `CHECK (quantity > 0)` alone may allow a NULL quantity.

### Answers

1. Define `email VARCHAR2(200) NOT NULL UNIQUE` or add named `NOT NULL` and `UNIQUE` constraints.
2. A CHECK condition that evaluates to unknown for NULL is not false, so the row can pass. Add `NOT NULL` to require a quantity.

### Further reading

- [Oracle SQL Language Reference: Constraints](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/constraint.html)
- [Oracle SQL Language Reference: CREATE TABLE](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/CREATE-TABLE.html)
