# 45. Best practices and common pitfalls

Use these habits in everyday Oracle work:

- Select the columns you need; use an explicit `ORDER BY` when order matters.
- Bind application values; never concatenate untrusted input into SQL.
- Define primary keys, foreign keys, `NOT NULL`, `UNIQUE`, and `CHECK` constraints to protect data.
- Use transactions for related changes and commit or roll back deliberately.
- Keep DDL, credentials, and data migrations under separate, reviewed controls.
- Measure query performance with representative data before adding indexes or hints.
- Use least privilege; do not run applications as `SYS`, `SYSTEM`, or a broad DBA account.
- Test backups by restoring them, and test deployment/recovery procedures safely.

Frequent mistakes include comparing with `= NULL` instead of `IS NULL`, updating without a `WHERE`, forgetting join conditions, relying on accidental row order, using `NOT IN` when a subquery may contain NULL, formatting a date column in every filter, and hiding errors with `WHEN OTHERS THEN NULL`.

A practical pre-change checklist is: What rows will this affect? Can I preview them? Is there a backup or rollback plan? Which schema/service am I connected to? Who owns the transaction? How will I verify the result? If any answer is unclear, pause and test in a lab.

## Practice

1. **Exercise:** Fix `WHERE email = NULL`.
2. **Challenge:** Name three checks before running a broad `UPDATE`.

### Answers

1. Use `WHERE email IS NULL`.
2. Preview matching rows, verify schema/service and predicate, confirm transaction/backup plan, and check the affected-row count before committing.

### Further reading

- [Oracle SQL Language Reference](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/)
- [Oracle Database Security Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/dbseg/)
