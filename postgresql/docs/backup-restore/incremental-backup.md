---
layout: page
title: "Incremental Backup in PostgreSQL"
description: Learn what incremental backups are, how they save changes since the latest backup, and how they compare with full and differential backups for PostgreSQL database recovery.
keywords: PostgreSQL incremental backup, incremental database backup, full backup, differential backup, backup strategies, pg_basebackup, WAL archiving, data recovery, database backup and restore
---

## **What is Incremental Backup?**

An **incremental backup** is a database backup method that saves only the data that has changed since the **most recent backup** (whether it was a full or incremental backup).

Instead of backing up the entire database every time, it saves only new or modified data. This reduces backup time and storage requirements.

### **1. Example of Incremental Backup**

Suppose a database contains 100 GB of data.

| Day       | Backup Type        | Data Backed Up |
| --------- | ------------------ | -------------- |
| Sunday    | Full Backup        | 100 GB         |
| Monday    | Incremental Backup | 5 GB           |
| Tuesday   | Incremental Backup | 3 GB           |
| Wednesday | Incremental Backup | 7 GB           |
| Thursday  | Incremental Backup | 2 GB           |

- Sunday: Complete database backup.
- Monday: Only changes made since Sunday's backup.
- Tuesday: Only changes made since Monday's backup.
- Wednesday: Only changes made since Tuesday's backup.
- Thursday: Only changes made since Wednesday's backup.

Storage efficient

&#x20;Only changed data is backed up after the initial full backup.

### **2. How Incremental Backup Works**

![PostgreSQL 教程: 增量备份 - Redrock Postgres](https://images.openai.com/static-rsc-4/JOK9N_aPsMYfgLmgugVzVcJP6czKfjoAl79-J1oul_NuxtidWoLu9SIiNo9wSxmn79X2_HY5BTB2QaCqF-3OzmFJukH5hpxGk4hrkzgDtE-IYpgB-QrnkoMaQ-4pGJpL2Sgx39jeXH6r-3hntdYtikbINyOY79TZJHhs6k_cJSc?purpose=inline)

[rockdata.net](https://www.rockdata.net/zh-cn/tutorial/admin-incremental-backup/)

1. First, take a full backup.
2. Take an incremental backup to save subsequent changes.
3. Repeat incremental backups according to the backup schedule.
4. For restoration, restore the full backup first.
5. Apply each subsequent incremental backup in the correct order.

### **3. Full Backup vs Incremental Backup**

| Feature          | Full Backup           | Incremental Backup                                          |
| ---------------- | --------------------- | ----------------------------------------------------------- |
| Data backed up   | Entire database       | Changes since the last backup                               |
| Backup time      | Usually longer        | Usually shorter                                             |
| Storage required | More                  | Less                                                        |
| Restoration      | Simpler               | Requires the full backup and subsequent incremental backups |
| Backup frequency | Usually less frequent | Can be frequent                                             |

### **4. Incremental vs Differential Backup**

These two methods are often confused.

- **Incremental Backup:** Saves changes since the most recent backup.
- **Differential Backup:** Saves changes since the most recent full backup.

Example:

| Day       | Incremental Backup | Differential Backup |
| --------- | ------------------ | ------------------- |
| Sunday    | Full: 100 GB       | Full: 100 GB        |
| Monday    | 5 GB               | 5 GB                |
| Tuesday   | 3 GB               | 8 GB                |
| Wednesday | 7 GB               | 15 GB               |

### **5. PostgreSQL**

PostgreSQL supports different backup approaches:

- **Logical backup:** Using `pg_dump` and `pg_dumpall`.
- **Physical backup:** Using tools such as `pg_basebackup`.
- **Continuous Archiving:** Archiving Write-Ahead Log (WAL) files, which can support Point-in-Time Recovery (PITR).

A key distinction: `pg_dump` does not provide native incremental backups. PostgreSQL physical backup and WAL archiving can be used to implement backup strategies that capture changes after a base backup.

**Remember:** Incremental backup saves only changes since the last backup, whereas differential backup saves changes since the last full backup.