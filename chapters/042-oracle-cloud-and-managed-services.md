# 42. Oracle Cloud and managed services

Oracle databases can run on your own servers, in virtual machines, or through managed cloud services. With a managed service, the provider handles some infrastructure and operations, while the customer remains responsible for areas such as data classification, access design, application security, cost controls, and sometimes database configuration. The exact responsibility split depends on the service.

Before choosing a service, identify database version and feature requirements, expected workload, region/data residency needs, connectivity, recovery objectives, maintenance windows, licensing terms, and budget. Compare the operational effort you retain, not only the advertised compute size. Cloud product names and options change; use current official product documentation and pricing for a real decision.

A safe learning flow is to create a sandbox, restrict network ingress, use a least-privileged account, store credentials securely, tag resources, set budget alerts, and delete resources when finished. Verify that deletion removes billable resources and retained backups according to policy. Never publish a connection string or wallet in a repository.

Cloud does not automatically mean secure, inexpensive, or highly available. Configure identity, networking, encryption, backups, monitoring, and service limits intentionally. Test restore and application reconnect behavior.

## Practice

1. **Exercise:** Name three responsibilities a customer may retain in a managed database service.
2. **Challenge:** Why set a budget alert for a learning environment?

### Answers

1. Data access control, application security, backup/recovery validation, credential handling, or cost management are examples.
2. Resources and storage can continue charging even when you stop actively using the lab; an alert helps reveal unexpected spend.

### Further reading

- [Oracle Cloud Infrastructure Database documentation](https://docs.oracle.com/en-us/iaas/Content/Database/home.htm)
- [Oracle Cloud Infrastructure security guidance](https://docs.oracle.com/en-us/iaas/Content/Security/Concepts/security_guide.htm)
