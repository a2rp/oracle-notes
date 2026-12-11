# 31. Collections and advanced PL/SQL

PL/SQL collections hold multiple values in memory. An associative array is indexed by keys and is convenient for temporary lookup. A nested table and a `VARRAY` are collection types that can also be used in SQL when defined appropriately. Choose the collection type based on access pattern, storage, and whether SQL needs to see it.

```sql
DECLARE
  TYPE name_list_t IS TABLE OF VARCHAR2(40) INDEX BY PLS_INTEGER;
  l_names name_list_t;
BEGIN
  l_names(1) := 'Asha';
  l_names(2) := 'Kabir';
  DBMS_OUTPUT.PUT_LINE(l_names(1));
END;
/
```

Collections can be populated with `BULK COLLECT` and used in `FORALL` for batch processing. Bulk features reduce repeated crossings between the SQL and PL/SQL engines, but large collections can consume significant memory. Fetch in bounded batches for large datasets, and handle partial failures deliberately.

Other useful PL/SQL features include records, anchored types, package constants, conditional compilation in specialized cases, and compiler warnings. Keep logic simple and observable. Measure before optimizing; intricate collections are not automatically faster than one clear SQL statement.

## Practice

1. **Exercise:** What value does the sample print?
2. **Challenge:** Name one reason to fetch a large result in batches instead of all at once.

### Answers

1. `Asha`.
2. Batching limits memory use and can keep a long-running process responsive.

### Further reading

- [Oracle PL/SQL: Collections and Records](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/plsql-collections-and-records.html)
- [Oracle PL/SQL: Bulk SQL](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/bulk-sql-and-bulk-binding.html)
