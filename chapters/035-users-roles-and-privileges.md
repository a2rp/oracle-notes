# 35. Users, roles, and privileges

A database user is an identity used to connect and own or access objects. Privileges describe allowed actions. System privileges allow broad actions such as creating certain object types; object privileges allow actions on a specific object, such as `SELECT` on a table. A role groups privileges so they can be assigned consistently.

A DBA may create a learning account and grant only what the lab needs. For example, a schema owner that creates tables might need `CREATE SESSION` and carefully scoped object-creation privileges. Exact setup depends on Oracle version, container/PDB, and policy; do not copy administrator grants from a tutorial into production.

```sql
GRANT SELECT ON reporting.sales_summary TO analyst_user;
```

This gives `analyst_user` read access to that object, not unrestricted access to every table. Prefer roles for repeatable access patterns and least privilege for each account. Avoid granting powerful roles such as `DBA` to application accounts. Review inherited roles, direct grants, public grants, and privileges granted through roles when debugging permissions.

Object ownership and access are separate: a table can exist in another schema, and a user may need `owner.table_name` plus an appropriate grant or synonym. Revoking a privilege can affect dependent applications; manage access changes through review and testing.

## Practice

1. **Exercise:** What is the difference between a system privilege and an object privilege?
2. **Challenge:** An app only reads one report table. Should it get broad administrator access?

### Answers

1. System privileges permit classes of database actions; object privileges permit specified actions on a particular object.
2. No. Grant only the required `SELECT` access, preferably through a controlled role or view where suitable.

### Further reading

- [Oracle Database Security Guide: Managing User Accounts and Security](https://docs.oracle.com/en/database/oracle/oracle-database/23/dbseg/)
- [Oracle SQL Language Reference: GRANT](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/GRANT.html)
