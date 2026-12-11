# 29. Triggers and auditing

A trigger runs automatically when a configured database event occurs, such as an insert or update on a table. Row-level triggers use `FOR EACH ROW` and can reference `:OLD` and `:NEW` values. Triggers can enforce certain cross-cutting rules or write audit records, but they also create behavior that is not visible in the statement that fired them.

```sql
CREATE OR REPLACE TRIGGER products_price_audit_trg
AFTER UPDATE OF price ON products
FOR EACH ROW
BEGIN
  IF :OLD.price <> :NEW.price THEN
    INSERT INTO product_price_audit
      (product_id, old_price, new_price, changed_at)
    VALUES
      (:NEW.product_id, :OLD.price, :NEW.price, SYSTIMESTAMP);
  END IF;
END;
/
```

The audit table and permissions must be designed appropriately. This example needs decisions about NULL prices, actor identity, retention, and whether failed business transactions should also roll back audit rows (normally transaction consistency means they do). Avoid committing inside ordinary DML triggers; mutating-table and recursion issues can result from poorly designed trigger logic.

Prefer explicit application or package logic when it is easier to understand and test. Use triggers sparingly, document them, and check for all triggers on a table before diagnosing unexpected changes. Database auditing features may be more suitable for security events than custom row triggers.

## Practice

1. **Exercise:** What do `:OLD.price` and `:NEW.price` represent in an update trigger?
2. **Challenge:** Why can hidden trigger side effects make debugging harder?

### Answers

1. The prior and resulting price values for the current row.
2. A single visible update may cause extra writes or errors. Developers must inspect trigger code and understand ordering and transaction behavior.

### Further reading

- [Oracle PL/SQL: Triggers](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/plsql-triggers.html)
- [Oracle Database Security Guide: Auditing](https://docs.oracle.com/en/database/oracle/oracle-database/23/dbseg/introduction-to-auditing.html)
