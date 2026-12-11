# 46. Guided projects and capstone

Build a tiny order-tracking schema in a disposable practice account. It will practice keys, constraints, joins, grouping, transactions, and safe query habits.

## Step 1: Create the tables

```sql
CREATE TABLE customers (
  customer_id NUMBER PRIMARY KEY,
  full_name VARCHAR2(100) NOT NULL
);

CREATE TABLE products (
  product_id NUMBER PRIMARY KEY,
  product_name VARCHAR2(100) NOT NULL,
  price NUMBER(10,2) NOT NULL CHECK (price >= 0)
);

CREATE TABLE orders (
  order_id NUMBER PRIMARY KEY,
  customer_id NUMBER NOT NULL REFERENCES customers(customer_id),
  order_date DATE DEFAULT SYSDATE NOT NULL
);

CREATE TABLE order_items (
  order_id NUMBER NOT NULL REFERENCES orders(order_id),
  line_no NUMBER NOT NULL,
  product_id NUMBER NOT NULL REFERENCES products(product_id),
  quantity NUMBER(8,0) NOT NULL CHECK (quantity > 0),
  unit_price NUMBER(10,2) NOT NULL CHECK (unit_price >= 0),
  CONSTRAINT order_items_pk PRIMARY KEY (order_id, line_no)
);
```

## Step 2: Insert sample data

```sql
INSERT INTO customers VALUES (1, 'Asha Rao');
INSERT INTO products VALUES (101, 'Notebook', 4.50);
INSERT INTO products VALUES (102, 'Pen', 1.25);
INSERT INTO orders (order_id, customer_id) VALUES (5001, 1);
INSERT INTO order_items VALUES (5001, 1, 101, 2, 4.50);
INSERT INTO order_items VALUES (5001, 2, 102, 3, 1.25);
COMMIT;
```

The order total should be `2 * 4.50 + 3 * 1.25 = 12.75`. Calculate it rather than storing a second value that can drift from its lines:

```sql
SELECT o.order_id, c.full_name,
       SUM(oi.quantity * oi.unit_price) AS order_total
FROM orders o
JOIN customers c ON c.customer_id = o.customer_id
JOIN order_items oi ON oi.order_id = o.order_id
GROUP BY o.order_id, c.full_name;
```

## Exercises and challenges

1. List each order line with product name, quantity, unit price, and line total.
2. Find customers with no orders.
3. Add a second customer and verify the first customer’s report is unchanged.
4. Add a procedure that accepts an order ID and returns its total; handle an unknown order clearly.
5. Challenge: prevent deleting a product that appears in an order while preserving the historical line price.

### Answers

1. Join `order_items` to `products` on `product_id`; calculate `quantity * unit_price` as `line_total`.
2. `SELECT c.customer_id, c.full_name FROM customers c LEFT JOIN orders o ON o.customer_id = c.customer_id WHERE o.order_id IS NULL;`
3. Insert a distinct customer ID, commit, then rerun the order report. It should still show only order 5001 for Asha.
4. Use a PL/SQL procedure with an `OUT NUMBER` parameter and `SELECT SUM(quantity * unit_price) INTO ... FROM order_items WHERE order_id = ...`; define behavior for no matching items and catch/raise a clear error. `SUM` alone returns NULL for no rows, so use `COALESCE` only if zero is the intended business rule.
5. Keep a foreign key from `order_items.product_id` to `products`; do not cascade-delete historical order lines. The stored `unit_price` preserves sale-time price. Prefer marking products inactive over deleting used catalog rows.

### Further reading

- [Oracle SQL Language Reference](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/)
- [Oracle PL/SQL Language Reference](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/)
