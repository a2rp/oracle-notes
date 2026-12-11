# 5. Sample schema and learning database

Examples are easier to understand when everyone imagines the same tables. This course uses a small shop: customers place orders, and each order contains one or more order items. A simplified starting point is:

```sql
CREATE TABLE customers (
  customer_id NUMBER PRIMARY KEY,
  full_name   VARCHAR2(100) NOT NULL,
  email       VARCHAR2(200) UNIQUE
);

CREATE TABLE products (
  product_id   NUMBER PRIMARY KEY,
  product_name VARCHAR2(100) NOT NULL,
  price        NUMBER(10,2) NOT NULL CHECK (price >= 0)
);
```

Later chapters add `orders` and `order_items`. The keys connect rows: `orders.customer_id` refers to `customers.customer_id`, while `order_items.product_id` refers to `products.product_id`. Each table has a clear purpose; product price is stored once in the product catalog, and the order item stores the quantity bought.

## Add practice rows

```sql
INSERT INTO customers (customer_id, full_name, email)
VALUES (1, 'Asha Rao', 'asha@example.test');

INSERT INTO products (product_id, product_name, price)
VALUES (101, 'Notebook', 4.50);

COMMIT;
```

`COMMIT` makes the transaction’s changes permanent for the current database session. Use your own schema and a disposable practice environment. If an insert fails, read the error before repeating it; a primary-key error may mean the row was already added.

## Resetting and safe practice

Avoid giving beginners a script that drops tables automatically. If you want a clean lab, create a separate practice schema or use unique IDs. Before running cleanup statements, confirm the target schema and understand whether the statement can be rolled back. DDL such as `CREATE TABLE` has transaction behavior that differs from ordinary row changes.

## Practice

1. **Exercise:** Insert a second product with ID `102`, name `Pen`, and price `1.25`.
2. **Challenge:** Why should `order_items` store a `product_id` instead of copying the product’s name into every order row?

### Answers

1. `INSERT INTO products (product_id, product_name, price) VALUES (102, 'Pen', 1.25);` Then commit if you want to keep the change.
2. A foreign key keeps the relationship consistent and avoids repeated product-name data. A real order may also need a historical description/price snapshot; that is a separate business rule and should be modeled deliberately.

### Further reading

- [Oracle SQL Language Reference: CREATE TABLE](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/CREATE-TABLE.html)
