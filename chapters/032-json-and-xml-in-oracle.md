# 32. JSON and XML in Oracle

Relational columns are usually best for stable, frequently filtered facts. JSON and XML are useful when data has a flexible document shape or must be exchanged with other systems. Oracle offers SQL/JSON functions and, in supported releases, a native `JSON` data type. Older releases may store JSON in character or LOB columns with validation constraints. Check the version-specific guide before using native features.

```sql
SELECT JSON_VALUE(payload, '$.customer.name' RETURNING VARCHAR2(100)) AS customer_name
FROM api_events;
```

`JSON_VALUE` extracts a scalar value; other SQL/JSON functions can test or project document structure. A JSON path such as `$.customer.name` describes the location. Validate incoming documents and decide what should happen for missing keys, invalid JSON, or values of the wrong type. Frequently queried fields may deserve relational columns or suitable indexes.

Oracle XML DB supports storing and querying XML. XML functions such as `XMLTABLE` can project XML elements into relational rows. XML namespaces and schemas add complexity, so begin with the exact document shape and test with representative input.

Do not assume every Oracle installation supports every JSON type or function. A script using newer syntax may fail on an older database. Keep structured, transactional facts relational when that gives stronger integrity and simpler queries; use document types where flexibility or interoperability justifies them.

## Practice

1. **Exercise:** What value does the example attempt to extract?
2. **Challenge:** Give one reason to store a frequently filtered JSON field as a relational column.

### Answers

1. The scalar at `customer.name` in each `payload` document.
2. A typed relational column can enforce constraints and make indexing, joins, and query intent clearer.

### Further reading

- [Oracle JSON Developer’s Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/adjsn/)
- [Oracle XML DB Developer’s Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/adxdb/)
- [Oracle overview of JSON in Oracle Database](https://docs.oracle.com/en/database/oracle/oracle-database/23/adjsn/overview-json-oracle-database.html)
