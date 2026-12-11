# 47. Glossary and reference

## Glossary

- **Aggregate:** Function that summarizes multiple rows, such as `COUNT` or `SUM`.
- **Bind variable:** A value supplied separately from SQL text by a client or PL/SQL dynamic statement.
- **CDB / PDB:** Container database / pluggable database in Oracle’s multitenant architecture.
- **Constraint:** A database-enforced rule such as a primary key or check.
- **Cursor:** A handle to a SQL result set used by PL/SQL or a client.
- **Data dictionary:** Oracle metadata views describing database objects and configuration.
- **DDL:** Data Definition Language; statements that define objects, such as `CREATE TABLE`.
- **DML:** Data Manipulation Language; statements that query or change rows, such as `SELECT`, `INSERT`, `UPDATE`, and `DELETE`.
- **Foreign key:** Constraint that links child rows to a parent key.
- **Index:** Structure that can help find rows, with storage and write-maintenance costs.
- **Instance:** Running Oracle memory structures and processes serving a database.
- **Join:** Operation that combines rows from related sources.
- **NULL:** Missing, unknown, or inapplicable value; test it with `IS NULL`.
- **PL/SQL:** Oracle’s procedural language for database programs.
- **Primary key:** Unique, non-NULL identifier for a row.
- **Redo:** Oracle change information used for recovery and standby synchronization.
- **RMAN:** Oracle Recovery Manager for database backup and recovery.
- **Schema:** Collection of objects owned by a database user.
- **Sequence:** Object that generates numeric values; values can have gaps.
- **SQL:** Language for defining, querying, and changing relational data.
- **Transaction:** Unit of work finalized with `COMMIT` or undone with `ROLLBACK`.
- **View:** Named query; a materialized view stores query results for refresh.

## Quick references

Use version-matched documentation for syntax, limits, and feature availability:

- [Oracle Database Concepts](https://docs.oracle.com/en/database/oracle/oracle-database/23/cncpt/)
- [Oracle SQL Language Reference](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/)
- [Oracle PL/SQL Language Reference](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/)
- [Oracle Database Security Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/dbseg/)
- [Oracle Database Backup and Recovery User’s Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/bradv/)
- [Oracle Database SQL Tuning Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/tgsql/)

## Final self-check

Can you model related tables, write filtered and grouped queries, use joins and subqueries, protect DML with transactions, create simple PL/SQL, explain bind variables, and describe how backup, security, and performance fit into a database system? If not, revisit the linked chapters and repeat the capstone in a fresh practice schema.

## Practice

1. **Exercise:** Which command makes the current transaction’s changes permanent?
2. **Challenge:** State one difference between a regular view and a materialized view.

### Answers

1. `COMMIT`.
2. A regular view stores a query definition; a materialized view stores query results and must be refreshed.
