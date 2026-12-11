# 16. Transactions and concurrency

A transaction is a logical unit of work. `COMMIT` makes its changes permanent; `ROLLBACK` cancels uncommitted work. `SAVEPOINT` marks a point that you can roll back to without discarding the entire transaction.

```sql
UPDATE accounts SET balance = balance - 50 WHERE account_id = 1;
SAVEPOINT after_debit;
UPDATE accounts SET balance = balance + 50 WHERE account_id = 2;
-- If validation succeeds:
COMMIT;
-- If later work fails, you could use: ROLLBACK TO after_debit;
```

A money transfer illustrates why related updates belong in one transaction: either both sides should succeed or neither should. Add predicates and checks so exactly the intended account rows are updated, and handle errors in the application or PL/SQL.

Oracle uses multiversion concurrency control so queries generally read a consistent view of data while other sessions work. Changes can still conflict. Row locks coordinate writers; another session updating the same row may wait until the first transaction ends. Keep transactions short, update rows in a consistent order where possible, and always commit or roll back intentionally.

Important Oracle behavior: many DDL statements such as `CREATE TABLE` cause implicit commits. Do not assume you can roll back a schema change the same way as an ordinary `UPDATE`. Test schema scripts in a disposable environment and use version control for them.

## Practice

1. **Exercise:** Which statement discards uncommitted changes?
2. **Challenge:** Why should a transfer not commit after only the debit?

### Answers

1. `ROLLBACK;` (or `ROLLBACK TO savepoint_name` for work after a savepoint).
2. A failure before crediting would destroy the accounting invariant and the user’s funds. Commit only after both operations and their checks succeed.

### Further reading

- [Oracle Database Concepts: Transactions](https://docs.oracle.com/en/database/oracle/oracle-database/23/cncpt/transactions.html)
- [Oracle SQL Language Reference: COMMIT](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/COMMIT.html)
