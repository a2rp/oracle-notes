# 38. Export, import, and Data Pump

Oracle Data Pump Export (`expdp`) and Import (`impdp`) move logical database objects and data using dump files. They are useful for migrations, schema copies, and selected data movement. They are not a replacement for a tested RMAN physical backup and recovery strategy.

Data Pump uses a database `DIRECTORY` object that maps a logical name to a server-side filesystem path. The dump file is generally written/read by the database server process, not automatically by the client computer. A DBA creates or manages the directory object and grants the required read/write privileges. Never assume that a path on your laptop is visible to the database server.

A conceptual workflow is:

1. Prepare a secured server-side directory and permissions.
2. Export the intended schema or tables with reviewed filters.
3. Protect the dump file because it may contain sensitive information.
4. Import into a test schema or environment and review logs.
5. Validate row counts, constraints, grants, and application behavior before cutover.

Options and command syntax vary by release and task. Exports can include metadata, data, or both; transforms, remaps, and filters can affect results. Practice in a disposable environment, and do not overwrite production objects until a migration plan and rollback strategy are approved.

## Practice

1. **Exercise:** Is a Data Pump dump automatically a physical RMAN backup?
2. **Challenge:** Why might `expdp` not see a file path on your local workstation?

### Answers

1. No. Data Pump is a logical export/import mechanism; RMAN serves physical backup and recovery needs.
2. The directory path belongs to the database server filesystem and must be exposed through an Oracle `DIRECTORY` object with appropriate privileges.

### Further reading

- [Oracle Database Utilities: Data Pump](https://docs.oracle.com/en/database/oracle/oracle-database/23/sutil/oracle-data-pump.html)
