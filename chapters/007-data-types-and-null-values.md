# 7. Data types and NULL values

A column’s data type defines the kind of value it can store. Common Oracle types include `NUMBER` for numeric values, `VARCHAR2(n)` for variable-length text, `CHAR(n)` for fixed-length text, `DATE` for date and time to seconds, and `TIMESTAMP` for fractional seconds. `NUMBER(8,2)` allows up to eight digits total with two digits after the decimal point. Choose a type that matches the meaning of the data; a phone number is text because you do not add or multiply it.

```sql
CREATE TABLE appointments (
  appointment_id NUMBER PRIMARY KEY,
  patient_name   VARCHAR2(100) NOT NULL,
  starts_at      TIMESTAMP NOT NULL,
  notes          VARCHAR2(1000)
);
```

`NULL` means the value is missing, unknown, or not applicable. It is not the same as zero or an empty string. Comparisons with `NULL` evaluate to “unknown,” so use `IS NULL` and `IS NOT NULL`, not `= NULL`.

```sql
SELECT appointment_id
FROM appointments
WHERE notes IS NULL;
```

For arithmetic, a NULL input generally makes the result NULL. `NVL(value, replacement)` and `COALESCE(value, ...)` can supply a fallback, but choose a replacement only when it makes sense. For example, showing missing optional notes as `'(none)'` is reasonable; treating a missing salary as zero may mislead reports.

Date literals and formatting deserve care. Prefer explicit conversions or typed literals rather than depending on a session’s display format. For example, `DATE '2026-01-15'` is an unambiguous date literal.

## Practice

1. **Exercise:** Find rows whose `notes` are unknown.
2. **Challenge:** Why is `WHERE notes = NULL` incorrect? Write a correct predicate.

### Answers

1. `SELECT * FROM appointments WHERE notes IS NULL;`
2. NULL is not compared with ordinary equality. Use `WHERE notes IS NULL` (or `IS NOT NULL`).

### Further reading

- [Oracle SQL Language Reference: Data Types](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/Data-Types.html)
- [Oracle SQL Language Reference: NULL conditions](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/Null-Conditions.html)
