---
layout: page
title: "Point-in-Time Recovery (PITR) in PostgreSQL"
description: Learn how PostgreSQL Point-in-Time Recovery (PITR) works using base backups and Write-Ahead Log (WAL) archiving to restore a database to a specific date and time.
keywords: PostgreSQL PITR, point-in-time recovery, PostgreSQL recovery, WAL archiving, Write-Ahead Logging, base backup, database backup and restore, PostgreSQL disaster recovery, recovery target time
---

## **What Is Point-in-Time Recovery (PITR) in PostgreSQL?**

**Point-in-Time Recovery (PITR)** is a PostgreSQL database recovery technique that allows you to restore a database to a specific date and time.

Instead of restoring a database only to the time when a backup was created, PITR allows you to recover the database to a particular moment before an error or data loss occurred.

### **1. Real-Life Example**

Suppose a university maintains a PostgreSQL database containing student records.

Consider the following situation:

| Date and Time | Activity                                       |
| ------------- | ---------------------------------------------- |
| 08:00 AM      | Database backup created                        |
| 10:00 AM      | New student records added                      |
| 11:00 AM      | Examination results updated                    |
| 12:00 PM      | Important student records accidentally deleted |
| 01:00 PM      | Problem discovered                             |

If the university has configured Point-in-Time Recovery, it can restore the database to **11:59 AM**, just before the accidental deletion.

This helps recover the records that existed before the problem occurred.

### **2. How Does PITR Work?**

PostgreSQL uses two important components for Point-in-Time Recovery:

**1. Base Backup**

A complete physical backup of the PostgreSQL database cluster.

**2. WAL (Write-Ahead Logging) Archives**

WAL files contain records of database changes. PostgreSQL continuously generates WAL records as database operations occur.

By combining a base backup with the archived WAL files, PostgreSQL can replay database changes up to a specific point in time.

![Incremental Backup with PostgreSQL 17 - DEV Community](https://images.openai.com/static-rsc-4/DGpWv9SF2mG70ufGWBtTe6ZEvGox8Q2AMBU_gQGzcwpjji6MdFBflUAEsvKlAI1LH9tg2k-TE3I8wcbhZX3IsRf35gm_ges22e0hPviLrtBMu-bIriPDozGPyP0VijfLa2xa9vD8cd7aBaySkAauTEpu_MBv4TtyeC5WFYiE9Q8?purpose=inline)

[dev.to](https://dev.to/camptocamp-geo/incremental-backup-with-postgresql-17-47e8)

### **3. PITR Recovery Process**

The general process is:

1. Create a base backup of the PostgreSQL database cluster.
2. Enable WAL archiving.
3. Store archived WAL files in a separate location.
4. If data loss occurs, restore the base backup.
5. Configure PostgreSQL to replay WAL files.
6. Specify the recovery target date and time.
7. Start PostgreSQL recovery.
8. PostgreSQL replays changes until the specified recovery point.

### **4. Example of PITR Configuration**

In PostgreSQL, WAL archiving can be configured in `postgresql.conf`.

```sql
wal_level = replica

archive_mode = on

archive_command = 'copy "%p" "D:\\pg_archive\\%f"'
```

*Note: This is a Windows example. The archive directory must exist, and the PostgreSQL service account must have appropriate permissions.*

A recovery target can be specified in `postgresql.conf` or a recovery configuration file, depending on the PostgreSQL version.

For example:

```sql
recovery_target_time = '2026-12-07 11:59:00+05'
recovery_target_action = 'pause'
```

This instructs PostgreSQL to stop recovery at the specified time for inspection.

### **5. Difference Between Normal Backup and PITR**

| Feature              | Normal Backup            | Point-in-Time Recovery            |
| -------------------- | ------------------------ | --------------------------------- |
| Recovery             | Backup creation time     | Specific date and time            |
| WAL archiving        | Not necessarily required | Required                          |
| Recovery flexibility | Limited                  | High                              |
| Data recovery        | From backup              | From backup plus WAL archives     |
| Configuration        | Relatively simple        | Requires additional configuration |

### **6. Important Terms**

| Term            | Meaning                                                        |
| --------------- | -------------------------------------------------------------- |
| Base Backup     | Physical backup of a database cluster                          |
| WAL             | Write-Ahead Log                                                |
| WAL Archiving   | Saving completed WAL files to another location                 |
| PITR            | Recovering a database to a specific point in time              |
| Recovery Target | The date and time or transaction at which recovery should stop |

### **7. Practical Example**

Imagine that a university database contains 10,000 student records.

- At 08:00 AM, a base backup is created.
- Between 08:00 AM and 12:00 PM, several records are added and updated.
- At 12:00 PM, an administrator accidentally deletes 500 records.
- At 12:15 PM, the problem is discovered.

Using PITR, the database administrator can restore the database to 11:59 AM, provided the required WAL archives are available.
