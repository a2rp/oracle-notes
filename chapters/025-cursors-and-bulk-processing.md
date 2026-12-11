# 25. Cursors and bulk processing

A cursor represents a query’s result set. A cursor `FOR` loop is a convenient way to process query rows one at a time; PL/SQL opens, fetches, and closes the cursor automatically:

```sql
BEGIN
  FOR r IN (SELECT customer_id, full_name FROM customers ORDER BY customer_id) LOOP
    DBMS_OUTPUT.PUT_LINE(r.customer_id || ': ' || r.full_name);
  END LOOP;
END;
/
```

This is useful when each row needs procedural work that cannot be expressed naturally in SQL. If the goal is a bulk change, prefer one set-based statement:

```sql
UPDATE products SET price = price * 1.05 WHERE price < 10;
```

For explicit control, declare a cursor, `OPEN` it, `FETCH` rows, and `CLOSE` it. Ensure every path closes the cursor; cursor `FOR` loops reduce this resource-management burden. Implicit cursor attributes such as `SQL%ROWCOUNT` report facts about the most recently executed DML statement.

When procedural processing of many rows is genuinely necessary, `BULK COLLECT` fetches batches and `FORALL` sends DML in batches, reducing SQL-to-PL/SQL context switches. They can use more memory and need error-handling decisions such as `SAVE EXCEPTIONS`; choose a batch size suitable for the workload and test it.

## Practice

1. **Exercise:** Use a cursor `FOR` loop to print product names.
2. **Challenge:** Should a simple price increase for every product below 10 use a row-by-row loop?

### Answers

1. `BEGIN FOR r IN (SELECT product_name FROM products) LOOP DBMS_OUTPUT.PUT_LINE(r.product_name); END LOOP; END; /`
2. No. Use one `UPDATE` statement; set-based SQL is clearer and avoids unnecessary per-row procedural work.

### Further reading

- [Oracle PL/SQL: Cursors](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/cursors-overview.html)
- [Oracle PL/SQL: Bulk SQL and bulk binding](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/bulk-sql-and-bulk-binding.html)
