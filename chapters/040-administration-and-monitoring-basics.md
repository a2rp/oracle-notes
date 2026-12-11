# 40. Administration and monitoring basics

Database administration keeps a database available, secure, and observable. A DBA monitors availability, storage, sessions, workload, backups, errors, capacity, and security. Oracle’s architecture includes a container database (CDB) and pluggable databases (PDBs) in multitenant deployments. Connect to the intended PDB for application work; connecting to the root container can expose a different administrative context.

Start with read-only inspection. `V$` dynamic performance views provide instance and workload information; access may require grants. `DBA_` views expose broad metadata to authorized administrators. Monitoring tools and Oracle Enterprise Manager can help, but always use the access and retention policies of the environment.

Useful operational questions include: Is the service up? Are connections accumulating? Is storage nearing a limit? Did scheduled backups complete? Are invalid objects or repeated errors growing? Is a query consuming unusual resources? Capture timestamps and context before making changes. Use change control for configuration changes and keep a rollback plan.

Do not run `SHUTDOWN`, parameter changes, storage modifications, or broad user/role changes on a shared or production database unless you are the authorized operator and understand the impact. Administrative commands may require specific privileges and can interrupt other users.

## Practice

1. **Exercise:** Why confirm the current PDB/service before creating objects?
2. **Challenge:** Name four health areas to monitor.

### Answers

1. The same username or object name can have different meaning in different container contexts; you must operate on the intended database.
2. Availability, storage/capacity, workload/performance, backup status, errors, sessions, and security are all valid examples.

### Further reading

- [Oracle Database Concepts](https://docs.oracle.com/en/database/oracle/oracle-database/23/cncpt/)
- [Oracle Database Administrator’s Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/admin/)
