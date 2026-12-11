# 2. Relational database fundamentals

A relational database represents information in **tables**. A table has columns (the kinds of facts) and rows (individual records). In a `students` table, columns might be `student_id`, `name`, and `email`; one row represents one student. A column has a data type, while a row should describe one entity consistently.

A **primary key** identifies each row uniquely. A **foreign key** connects a row to a row in another table. For example, `orders.customer_id` can refer to `customers.customer_id`. This prevents an order from referring to a customer that does not exist, when the constraint is defined. Relationships are often one-to-many: one customer can have many orders. A many-to-many relationship is usually represented by a linking table, such as `enrollments(student_id, course_id)`.

## Example

```sql
CREATE TABLE customers (
  customer_id NUMBER PRIMARY KEY,
  full_name   VARCHAR2(100) NOT NULL
);

CREATE TABLE orders (
  order_id    NUMBER PRIMARY KEY,
  customer_id NUMBER NOT NULL,
  order_date  DATE NOT NULL,
  CONSTRAINT orders_customer_fk
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
```

The foreign key makes the relationship explicit. The database can reject an order with an unknown customer ID. Good table design avoids storing a comma-separated list of several values in one column; separate rows or a related table are easier to validate and query.

## Normalization, briefly

Normalization is the practice of arranging data to reduce unnecessary duplication and update mistakes. If a customer’s address is copied into every order row, changing the address requires many updates. Keeping customer details once in `customers` and referring to that row from `orders` usually avoids this problem. Denormalization can be useful for performance in some systems, but it should be a deliberate decision.

## Practice

1. **Exercise:** What key would connect `books` to `loans` if each loan records the borrowed book?
2. **Challenge:** A table has one column called `phone_numbers` containing `555-0100, 555-0101`. Suggest a cleaner model.

### Answers

1. `loans.book_id` should be a foreign key referencing the primary key of `books` (assuming each loan row refers to one book).
2. Store one phone number per row in a related table such as `customer_phones(customer_id, phone_number)`. Add a primary key or unique rule suitable for the application.

### Further reading

- [Oracle Database Concepts: relational data structures](https://docs.oracle.com/en/database/oracle/oracle-database/23/cncpt/relational-databases.html)
- [Oracle SQL Language Reference](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/)
