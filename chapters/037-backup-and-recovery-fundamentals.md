# 37. Backup and recovery fundamentals

A backup is a copy used to recover data after loss or corruption. A recovery plan defines how to restore the database and apply changes so it reaches an intended point in time. A backup is useful only if it is protected, recent enough for the required recovery point, and restorable within the required recovery time.

Oracle Recovery Manager (RMAN) is Oracle’s primary backup and recovery tool for database files. A DBA configures backup strategy, control-file and SPFILE protection, archived redo handling, retention, storage, and monitoring. Backups may be full or incremental; archived redo can help recover changes after a backup. Exact options depend on architecture and policy.

Important terms:

- **RPO:** how much data loss, measured in time, the business can tolerate.
- **RTO:** how long the service can be unavailable.
- **Restore:** copy backup files back into place.
- **Recover:** apply redo/changes to make the database consistent or reach a target time.

A backup job reporting success is not enough. Schedule restore/recovery tests in an isolated environment, verify application data, document ownership and credentials, and protect backup copies from ransomware or accidental deletion. Never test recovery by overwriting a production database.

## Practice

1. **Exercise:** Which measure describes acceptable downtime: RPO or RTO?
2. **Challenge:** Why must recovery be tested rather than only checking that backup files exist?

### Answers

1. RTO (Recovery Time Objective).
2. Files can be incomplete, corrupt, inaccessible, or too slow to restore; a test proves the procedure works and meets objectives.

### Further reading

- [Oracle Database Backup and Recovery User’s Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/bradv/)
- [Oracle Database Concepts: Backup and Recovery](https://docs.oracle.com/en/database/oracle/oracle-database/23/cncpt/backup-and-recovery.html)
