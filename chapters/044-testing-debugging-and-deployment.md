# 44. Testing, debugging, and deployment

Database code needs tests for both expected results and failure cases. Unit tests can verify a function or package routine; integration tests can verify SQL, constraints, permissions, and transactions against a real supported Oracle database. Use disposable schemas and deterministic seed data. Tests should clean up safely or roll back their changes.

A useful test checks behavior, not just that code compiles. For a discount procedure, test a valid discount, an invalid percentage, a nonexistent product, and a transaction rollback. Include boundary cases such as zero, maximum values, and NULL where allowed. Avoid tests that depend on row order unless the query specifies `ORDER BY`.

Treat DDL and PL/SQL as versioned migration scripts. A deployment plan should state the target schema, prerequisites, grants, expected duration, validation queries, and rollback or forward-fix plan. Oracle DDL often commits implicitly, so a deployment is not necessarily one transaction that can simply be rolled back. Test migrations on a representative copy first and keep application compatibility in mind during rolling deployments.

When debugging, capture the exact SQL/PLSQL, full error stack, database release, schema, and safe reproduction steps. Check compilation errors and invalid objects after deployment. Do not paste secrets or production personal data into public tickets.

## Practice

1. **Exercise:** Name four cases for a discount routine test suite.
2. **Challenge:** Why should a migration be tested with representative data volume?

### Answers

1. Valid discount, invalid percentage, product not found, and rollback/transaction behavior; boundary values are also useful.
2. Data volume affects execution time, locking, storage, and query plans; a script that works on ten rows may be disruptive on millions.

### Further reading

- [Oracle PL/SQL compile-time warnings and errors](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/compiling-and-running-pl-sql-programs.html)
- [Oracle Database SQL Tuning Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/tgsql/)
