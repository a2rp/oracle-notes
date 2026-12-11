# 10. Functions and expressions

An expression combines literals, columns, operators, and function calls to produce a value. Oracle provides character, numeric, date/time, conversion, and NULL-handling functions. Start with the functions that solve a clear need, and check the function reference for argument types and release-specific behavior.

```sql
SELECT UPPER(full_name) AS uppercase_name,
       LENGTH(full_name) AS name_length
FROM customers;
```

Common character functions include `UPPER`, `LOWER`, `LENGTH`, `SUBSTR`, and `TRIM`. Numeric examples include `ROUND`, `ABS`, and `CEIL`. Date/time examples include `CURRENT_DATE`, `SYSTIMESTAMP`, and date arithmetic. In Oracle, adding a number to a `DATE` adds that many days; use interval types/functions when the intended unit is hours or minutes.

Conversion functions include `TO_CHAR`, `TO_DATE`, and `TO_NUMBER`. For external text, specify a format model so results do not depend on session defaults:

```sql
SELECT TO_DATE('2026-04-09', 'YYYY-MM-DD') AS parsed_date
FROM dual;
```

Do not convert a date column to text in a filter when a date comparison can be used; applying a function to a column can make index usage harder and hide type mistakes. Prefer bind variables in application code, and match the bind’s data type to the column.

`COALESCE(a, b, c)` returns the first non-NULL expression. `NVL(a, b)` is Oracle-specific and substitutes `b` when `a` is NULL. Choose defaults that preserve the business meaning.

## Practice

1. **Exercise:** Display customer names in lowercase.
2. **Challenge:** Format `DATE '2026-04-09'` as `09-Apr-2026`.

### Answers

1. `SELECT LOWER(full_name) FROM customers;`
2. `SELECT TO_CHAR(DATE '2026-04-09', 'DD-Mon-YYYY') FROM dual;`

### Further reading

- [Oracle SQL Language Reference: SQL Functions](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/Functions.html)
- [Oracle SQL Language Reference: Format Models](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/Format-Models.html)
