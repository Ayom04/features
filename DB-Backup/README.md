# Backup & Disaster Recovery

## 1. Problem

Data protection is critical for a production registry.

The system needs a reliable backup and recovery strategy that protects production data against:

- Database corruption
- Accidental deletion
- Server failure
- Infrastructure failure
- Deployment mistakes
- Data loss
- Complete server/region failure

The backup system must not only create backups, but also prove that those backups can actually be restored.

---

# 2. Requirements

The system should provide:

- Automated daily backups to multiple locations
- Point-in-time recovery capability
- Backup verification and testing
- Incremental backups for efficiency
- Off-site backup copies
- Recovery RTO/RPO targets of **1 hour / 15 minutes**
- Regular disaster recovery drills
- Backup documentation and procedures

---

# 3. Proposed Solution

For PostgreSQL, use:

- **PostgreSQL WAL** for continuous change tracking
- **pgBackRest** for backup management
- **S3-compatible object storage** for off-site backups
- **Cron/systemd** for scheduled backup operations
- **Docker** for reproducible local testing
- **Automated restore tests** to verify backups
- **Documentation/runbooks** for disaster recovery procedures

The application itself should **not implement database backup logic**.

Instead, the repository should provide infrastructure and scripts around PostgreSQL's native backup capabilities.

---

# 4. Architecture

```text
                         PRODUCTION
                             │
                             ▼
                      ┌──────────────┐
                      │  PostgreSQL  │
                      └──────┬───────┘
                             │
                       WAL Archiving
                             │
                ┌────────────┴────────────┐
                │                         │
                ▼                         ▼
        ┌──────────────┐         ┌──────────────────┐
        │ Local Backup │         │ Off-site Storage │
        │   Storage    │         │   S3 / R2 / B2   │
        └──────┬───────┘         └────────┬─────────┘
               │                          │
               └────────────┬─────────────┘
                            ▼
                   Backup Verification
                            │
                            ▼
                  Temporary PostgreSQL
                            │
                     Restore + Tests
                            │
                            ▼
                      SUCCESS / FAIL
```

---

# 5. Backup Strategy

## Full Backups

Create a complete database backup periodically.

Example:

```text
Sunday
  ↓
FULL BACKUP
```

## Incremental Backups

During the rest of the week, use incremental backups.

```text
Sunday      FULL
Monday      INCREMENTAL
Tuesday     INCREMENTAL
Wednesday   INCREMENTAL
Thursday    INCREMENTAL
Friday      INCREMENTAL
Saturday    INCREMENTAL
```

This reduces:

- Storage requirements
- Backup duration
- Network bandwidth

---

# 6. Point-in-Time Recovery

Daily backups alone cannot satisfy a 15-minute RPO.

PostgreSQL WAL archiving should therefore be enabled.

Conceptually:

```text
Full Backup
     +
WAL 001
WAL 002
WAL 003
WAL 004
WAL 005
     ↓
Point-in-Time Recovery
```

If the database fails at:

```text
14:37
```

the system should be able to recover the database to a recent point before the failure.

Target:

```text
RPO ≤ 15 minutes
```

---

# 7. Backup Locations

Backups should exist in more than one location.

```text
                 PostgreSQL
                      │
              ┌───────┴───────┐
              ▼               ▼
       Local Backup       Off-site Backup
       Storage             S3 / R2 / B2
```

The off-site copy protects against complete infrastructure failure.

For local development/testing, an S3-compatible system such as **MinIO** can be used.

Production can use:

- Amazon S3
- Cloudflare R2
- Backblaze B2
- Other S3-compatible providers

---

# 8. Why pgBackRest?

Use **pgBackRest** instead of writing a custom backup system.

It provides functionality required by this project:

- Full backups
- Incremental backups
- Differential backups
- WAL archiving
- Point-in-time recovery
- Compression
- Encryption
- Backup verification
- Retention policies
- S3-compatible repositories
- Restore functionality

Example command:

```bash
pgbackrest --stanza=main backup
```

---

# 9. Backup Verification

Creating a backup does not mean the backup is valid.

The project should verify backups automatically.

The verification pipeline should be:

```text
Create Backup
     ↓
Verify Backup
     ↓
Create Temporary PostgreSQL
     ↓
Restore Backup
     ↓
Run Database Checks
     ↓
Run Application Tests
     ↓
Destroy Temporary Database
     ↓
Report Result
```

Example checks:

```sql
SELECT COUNT(*) FROM users;
SELECT COUNT(*) FROM organizations;
SELECT COUNT(*) FROM records;
```

Additional checks should verify:

- Tables exist
- Required indexes exist
- Foreign keys exist
- Critical records exist
- Database migrations are compatible
- Application can connect successfully

---

# 10. Automated Restore Testing

Create a script:

```text
scripts/restore-test.sh
```

Its responsibility:

```text
1. Create temporary PostgreSQL instance
2. Retrieve latest backup
3. Restore backup
4. Replay WAL
5. Run integrity checks
6. Run application tests
7. Record result
8. Destroy temporary PostgreSQL instance
```

A successful backup should therefore mean:

> "We created the backup and successfully restored it."

Not simply:

> "A backup file exists."

---

# 11. Disaster Recovery

Create a disaster recovery procedure for complete database/server failure.

Example:

```text
Production Database Failure
          │
          ▼
Provision Replacement Server
          │
          ▼
Install PostgreSQL
          │
          ▼
Install pgBackRest
          │
          ▼
Connect to Off-site Repository
          │
          ▼
Restore Latest Backup
          │
          ▼
Replay WAL
          │
          ▼
Run Integrity Checks
          │
          ▼
Start Application
          │
          ▼
Run Health Checks
          │
          ▼
Restore Production Traffic
```

---

# 12. RTO Target

## RTO = Recovery Time Objective

The maximum acceptable time to recover the service is:

```text
RTO ≤ 1 hour
```

This must be measured during disaster recovery drills.

Example:

```text
09:00  Database failure
09:05  Replacement server created
09:15  Backup restoration started
09:30  WAL replay completed
09:35  Application started
09:40  Health checks passed
09:45  Traffic restored
```

Result:

```text
RTO = 45 minutes
```

This satisfies:

```text
45 minutes < 1 hour
```

---

# 13. RPO Target

## RPO = Recovery Point Objective

The maximum acceptable amount of data loss is:

```text
RPO ≤ 15 minutes
```

Continuous WAL archiving should be used to achieve this.

The system should monitor the age of the latest successfully archived WAL.

For example:

```text
Latest WAL archived:
10:32

Current time:
10:38

WAL lag:
6 minutes
```

This is within the required:

```text
15-minute RPO
```

---

# 14. Disaster Recovery Drills

A disaster recovery process should be tested regularly.

Example monthly drill:

```text
1. Provision a clean server
2. Simulate production database failure
3. Retrieve off-site backup
4. Restore database
5. Replay WAL
6. Start application
7. Verify critical data
8. Run health checks
9. Measure RTO
10. Measure RPO
11. Document results
```

The drill should happen in an isolated environment and must not destroy the real production database.

---

# 15. Repository Structure

The repository can be structured like this:

```text
production-infrastructure-lab/
│
├── README.md
│
├── backup-recovery/
│   │
│   ├── README.md
│   │
│   ├── scripts/
│   │   ├── backup.sh
│   │   ├── verify-backup.sh
│   │   ├── restore-test.sh
│   │   └── disaster-recovery-test.sh
│   │
│   ├── postgres/
│   │   ├── pgbackrest.conf
│   │   └── restore.conf
│   │
│   ├── docker/
│   │   └── docker-compose.yml
│   │
│   └── docs/
│       ├── backup.md
│       ├── disaster-recovery.md
│       └── runbooks/
│           ├── database-recovery.md
│           ├── point-in-time-recovery.md
│           └── complete-server-failure.md
│
└── ...
```

The `...` represents future production features that can be added to the same repository.

---

# 16. Secrets Management

Credentials must never be committed.

Do NOT do:

```text
repo1-s3-key=...
repo1-s3-key-secret=...
```

Instead:

```text
Environment Variables
        │
        ▼
Secret Management
        │
        ▼
pgBackRest
```

Possible approaches:

- Docker secrets
- GitHub Actions secrets
- Environment variables
- Vault
- Cloud secret managers

---

# 17. Local Development

The project should be reproducible locally using Docker.

Example:

```text
Docker Compose
     │
     ├── PostgreSQL
     │
     ├── pgBackRest
     │
     └── MinIO
```

This allows developers to test:

```text
PostgreSQL
    ↓
Backup
    ↓
MinIO
    ↓
Restore
    ↓
Verification
```

without requiring a real cloud provider.

---

# 18. Implementation Tasks

## Phase 1 — PostgreSQL Backup

- [ ] Configure PostgreSQL WAL archiving
- [ ] Install/configure pgBackRest
- [ ] Create full backup
- [ ] Create incremental backup
- [ ] Configure backup retention
- [ ] Automate daily backups

## Phase 2 — Off-site Storage

- [ ] Configure S3-compatible storage
- [ ] Upload backups off-site
- [ ] Verify remote backups
- [ ] Configure encryption
- [ ] Configure retention policies

## Phase 3 — Point-in-Time Recovery

- [ ] Enable WAL archiving
- [ ] Test WAL restoration
- [ ] Implement PITR
- [ ] Test recovery to a specific timestamp
- [ ] Measure RPO

## Phase 4 — Backup Verification

- [ ] Implement backup integrity checks
- [ ] Create temporary PostgreSQL instance
- [ ] Automatically restore backups
- [ ] Run database integrity tests
- [ ] Run application tests
- [ ] Report verification status

## Phase 5 — Disaster Recovery

- [ ] Document complete database recovery
- [ ] Document complete server recovery
- [ ] Automate restore procedure
- [ ] Perform disaster recovery drill
- [ ] Measure RTO
- [ ] Measure RPO

## Phase 6 — Documentation

- [ ] Document backup architecture
- [ ] Document backup configuration
- [ ] Document restore procedure
- [ ] Document PITR procedure
- [ ] Document disaster recovery procedure
- [ ] Document troubleshooting
- [ ] Document DR drill results

---

# 19. Acceptance Criteria

### Automated and Reliable

- [ ] Backups run automatically every day
- [ ] Incremental backups are configured
- [ ] WAL is archived continuously
- [ ] Backup failures are detectable
- [ ] Backups are stored in multiple locations

### Backup Verification

- [ ] Backup integrity is automatically checked
- [ ] Backups can be restored successfully
- [ ] Restore tests run regularly
- [ ] Critical data is validated after restoration

### Recovery

- [ ] Point-in-time recovery works
- [ ] RTO is ≤ 1 hour
- [ ] RPO is ≤ 15 minutes
- [ ] Recovery procedure has been tested successfully

### Disaster Recovery

- [ ] Disaster recovery drill is performed regularly
- [ ] Results are documented
- [ ] Recovery procedure is reproducible
- [ ] Off-site backups can be accessed during infrastructure failure

### Documentation

- [ ] Backup procedure documented
- [ ] Restore procedure documented
- [ ] PITR procedure documented
- [ ] Disaster recovery runbook documented
- [ ] Troubleshooting documented

---

# 20. Definition of Done

This feature is considered complete when a production PostgreSQL database can be:

```text
BACKED UP
    ↓
STORED LOCALLY
    +
STORED OFF-SITE
    ↓
VERIFIED
    ↓
RESTORED
    ↓
RECOVERED TO A SPECIFIC POINT IN TIME
    ↓
VALIDATED
```

and the recovery process has been tested to demonstrate:

```text
RTO ≤ 1 hour
RPO ≤ 15 minutes
```

The repository should contain both the **implementation** and the **documentation/runbooks** required for another engineer to reproduce the entire backup and disaster recovery setup.
