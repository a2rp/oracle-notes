# 41. High availability: RAC and Data Guard

High availability reduces outage impact, but no single feature replaces a full recovery plan. Oracle Real Application Clusters (RAC) lets multiple instances on separate nodes access one database, helping with node failure and workload scaling when configured and operated correctly. It requires specialized cluster infrastructure and operational expertise.

Oracle Data Guard maintains one or more standby databases by transporting and applying redo from a primary database. A planned switchover or an unplanned failover can move service to a standby, depending on configuration and the event. Data Guard supports disaster recovery across sites; it does not remove the need for backups, testing, and application-level health checks.

RAC and Data Guard solve related but different failure scenarios. RAC can address certain server/instance failures within a cluster. Data Guard can protect against site-level outages and some data protection scenarios using a separate standby. Systems can combine them, but complexity and cost rise.

A real design starts from business targets: RPO, RTO, failure domains, data-loss tolerance, application reconnect behavior, network capacity, and operational readiness. Test failover and failback procedures safely; a standby that has never been tested may not meet expectations.

## Practice

1. **Exercise:** Which technology maintains a standby database using redo transport and apply?
2. **Challenge:** Does RAC alone guarantee recovery from a whole-site disaster?

### Answers

1. Oracle Data Guard.
2. No. A cluster can share a site failure domain; disaster recovery needs a separate site/standby strategy and tested procedures.

### Further reading

- [Oracle Data Guard overview](https://docs.oracle.com/en/database/oracle/oracle-database/23/haovw/oracle-data-guard.html)
- [Oracle Real Application Clusters documentation](https://docs.oracle.com/en/database/oracle/oracle-database/23/racad/)
