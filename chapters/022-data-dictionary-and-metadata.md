# 22. Data dictionary and metadata

Oracle maintains metadata about tables, columns, constraints, indexes, users, and other objects in data dictionary views. You can inspect objects you own with `USER_` views, objects you can access with many `ALL_` views, and database-wide information with `DBA_` views when authorized.

```sql
SELECT table_name
FROM user_tables
ORDER BY table_name;

SELECT column_name, data_type, nullable
FROM user_tab_columns
WHERE table_name = 'CUSTOMERS'
ORDER BY column_id;
```

Oracle commonly stores unquoted object names in uppercase in the dictionary. If you create quoted, case-sensitive identifiers, they must be referenced carefully; avoid them for beginner projects. The SQL Developer object browser and commands such as `DESC customers` (in supported clients) provide convenient alternatives.

You can inspect constraints and indexes through views such as `USER_CONSTRAINTS`, `USER_CONS_COLUMNS`, and `USER_INDEXES`. These views are useful for understanding a schema before writing queries. Dictionary views have different access scopes and columns; do not assume every account can see `DBA_` views.

Metadata is not the same as application data. A table can exist but contain no rows. A missing table from `USER_TABLES` may belong to another schema or may not be visible to the current account.

## Practice

1. **Exercise:** List tables owned by your current account.
2. **Challenge:** Your app cannot find a table, but a teammate says it exists. Name three checks.

### Answers

1. `SELECT table_name FROM user_tables ORDER BY table_name;`
2. Check current user/schema, the exact object owner/name, and whether the account has privileges or a synonym to access it. Also confirm the intended service/database.

### Further reading

- [Oracle Database Reference: Static Data Dictionary Views](https://docs.oracle.com/en/database/oracle/oracle-database/23/refrn/static-data-dictionary-views.html)
- [Oracle Database Concepts: Data Dictionary](https://docs.oracle.com/en/database/oracle/oracle-database/23/cncpt/data-dictionary-and-dynamic-performance-views.html)
