# 36. Security and secure coding

Database security protects confidentiality, integrity, and availability. Begin with least privilege, strong authentication, encrypted connections where required, careful secret handling, patching, and monitoring. Keep passwords and tokens out of SQL files, application source, shell history, logs, and public repositories. Use an approved secret manager or wallet and rotate credentials according to policy.

The most important application-side SQL safety habit is binding values rather than concatenating input:

```sql
-- In an application, use a bind parameter for the value:
SELECT customer_id, full_name
FROM customers
WHERE email = :email;
```

The placeholder syntax in application drivers varies, but the principle is the same. Parameterized queries reduce injection risk and preserve type handling. Validate business rules on the server as well as in the UI. Give an application account only the operations it needs, and avoid connecting as a schema owner or administrator.

Use TLS or the organization’s approved secure connection configuration when traffic crosses networks. Restrict network exposure, protect backups, review audit requirements, and avoid returning detailed Oracle errors to public users. Logs should help operators investigate without recording sensitive values unnecessarily.

Security is layered: constraints protect data shape, privileges protect access, application code protects requests, and monitoring helps detect misuse. Test security controls in an authorized environment and follow your organization’s policies.

## Practice

1. **Exercise:** What is safer for a query value: SQL concatenation or a bind parameter?
2. **Challenge:** Name two reasons not to use a DBA account from an application.

### Answers

1. A bind parameter keeps the value separate from SQL syntax and is safer.
2. It grants excessive privileges and makes application bugs or compromise far more damaging; it also obscures which operations the app actually needs.

### Further reading

- [Oracle Database Security Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/dbseg/)
- [Oracle SQL injection guidance](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/sql-injection.html)
