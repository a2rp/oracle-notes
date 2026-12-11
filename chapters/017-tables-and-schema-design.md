# 17. Tables and schema design

A schema is the logical home for database objects owned by a user. A table should represent one kind of thing or relationship. Give columns meaningful names, choose data types based on meaning, and decide which values are required. Store one fact in one place where practical; repeated facts create update and deletion anomalies.

A small order model could use:

```sql
CREATE TABLE orders (
  order_id    NUMBER PRIMARY KEY,
  customer_id NUMBER NOT NULL,
  order_date  DATE DEFAULT SYSDATE NOT NULL,
  status      VARCHAR2(20) DEFAULT 'NEW' NOT NULL
);

CREATE TABLE order_items (
  order_id   NUMBER NOT NULL,
  line_no    NUMBER NOT NULL,
  product_id NUMBER NOT NULL,
  quantity   NUMBER(8,0) NOT NULL,
  unit_price NUMBER(10,2) NOT NULL,
  CONSTRAINT order_items_pk PRIMARY KEY (order_id, line_no)
);
```

The composite primary key `(order_id, line_no)` identifies a line inside an order. The `unit_price` can represent the price agreed at purchase time even if the catalog price later changes. Add foreign keys and checks in the next chapter.

Avoid reserved words for object names, use a consistent naming convention, and do not encode changing business rules only in column names. Consider whether a value is a true fact, a derived value, or a snapshot needed for history. Design for correctness first; tune based on measured requirements.

## Practice

1. **Exercise:** Why might `order_items` have `quantity` instead of storing several product IDs in one `orders` row?
2. **Challenge:** Pick a key for `order_items` and explain whether it is composite or generated.

### Answers

1. One order can contain many product lines; one row per line enables validation, aggregation, and foreign keys.
2. `(order_id, line_no)` is a composite key. Another valid design could use a generated `order_item_id` plus a unique constraint on `(order_id, line_no)`.

### Further reading

- [Oracle Database Concepts: Schema Objects](https://docs.oracle.com/en/database/oracle/oracle-database/23/cncpt/schema-objects.html)
- [Oracle SQL Language Reference: CREATE TABLE](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/CREATE-TABLE.html)
