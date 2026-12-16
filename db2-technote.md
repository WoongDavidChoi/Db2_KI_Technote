# My Published Db2LUW Technote List 
Last modified: December 16, 2026

<br>

## 1. Hands-on for customer
- The Db2 Knowledge Center (manual) does not include actual hands-on/working scenarios for many Db2 commands. Thus, I published the following official Db2 technotes so that customers can understand the usage with precise input and output, and apply the scenarios in their own environments.
- Since 2024, I have led the Db2 deployment project.


### 1. [From source code to execution: Embedded SQL statements in C application](https://www.ibm.com/support/pages/source-code-execution-embedded-sql-statements-c-application)
- [Original Manual](https://www.ibm.com/docs/en/db2/11.5.x?topic=sql-programming) does not show the working scenario.
- Previously, you had to understand all the background just to run a simple application test, but this technote introduces a simple "hello world" program that customers can try right away.


### 2. [Hands-on for db2ha using active/passive configuration with a shared disk](https://www.ibm.com/support/pages/node/3285717)
- There was no manual for this in the IBM Db2 Knowledge Center.
- From this technote, the [next generation manual](https://www.ibm.com/docs/en/db2/11.5.x?topic=option-creating-pacemaker-managed-mutual-failover-db2-instance) was created.


### 3. [Hands-on for failover and takeover in db2ha using active/passive configuration](https://www.ibm.com/support/pages/hands-failover-and-takeover-db2ha-using-activepassive-configuration)
- This article shows how failover, failback, and takeover happen, with actual output.



### 4. [Hands-on example for JDBC tracing(jcc trace) by using DB2JccConfiguration.properties file](https://www.ibm.com/support/pages/node/1140448)
- I created a simple Java program, explained how to run it, and showed how to collect the trace data with it.



### 5. [Hands-on example for a new encrypted database](https://www.ibm.com/support/pages/hands-example-new-encrypted-database)
- The [Original Manual](https://www.ibm.com/docs/en/db2/11.5.x?topic=rest-db2-native-encryption) does not show the working scenario. You need to jump around multiple pages to implement native encryption.



### 6. [Hands-on example for PRUNE HISTORY command](https://www.ibm.com/support/pages/hands-example-prune-history-command)
- Db2 archive logs and recovery history entries should be managed by DBA and cleaned up regularly, but the restore set (the latest full backup and its related images and logs) must be kept.
- The manual only lists the options, so this technote compares the four variants with actual output: `PRUNE HISTORY`, `WITH FORCE OPTION` (removes entries without keeping a restore set), `AND DELETE` (also deletes the related archive logs while keeping the restore set), and `WITH FORCE OPTION AND DELETE`.



### 7. [Hands-on example for embedded optimization guidelines and optimization profile](https://www.ibm.com/support/pages/hands-example-embedded-optimization-guidelines-and-optimization-profile)
- "Optimization guidelines" and "optimization profiles" are similar to `pg_hint_plan` in PostgreSQL; they force a specific access plan at SQL compile time.
- This document explains how to apply hints to Db2 SQL statements.


### 8. [[DB2 Deployment] Failover Cluster using Microsoft Failover Clustering support in a virtualized environment](https://www.ibm.com/support/pages/node/7162162)
- Hands-on guide for deploying a Db2 failover cluster on Windows in a virtualized environment (cloud/VMware) using Microsoft Failover Clustering.
- Covers the setup with Active Directory Domain Services, iSCSI shared storage, and Failover Cluster Manager.


### 9. [[DB2 Deployment] Partitioned Database Environment](https://www.ibm.com/support/pages/node/7244914)
- Hands-on guide for building a Db2 Partitioned Database Environment (DPF) on Db2 11.5 and later, using a sample configuration.


### 10. [[DB2 Deployment] pureScale with Pacemaker on RHEL 9.6](https://www.ibm.com/support/pages/node/7286501)
- Hands-on guide for building a Db2 pureScale cluster managed by Pacemaker on RHEL 9.6.
- Uses a basic sample configuration without InfiniBand/RoCE, so it can be reproduced easily in a test environment.




<br>



<br>

## 2. Essentials for Production Down System
### 1. [Hands-on example for a table rebuild with noncorrupted pages only when restore and rollforward is not available](https://www.ibm.com/support/pages/node/3285765)
- When a table has corrupted pages and there is no usable backup/log chain for restore and rollforward, this technote shows how to rescue only the readable data.
- Step-by-step flow: find the corrupted table with `db2dart /DB` → extract DDL with `db2look` → dump the noncorrupted pages with `db2dart /DDEL` → drop and re-create the table → reload the data with `LOAD`.

### 2. [Hands-on example for online tablespace restore and rollforward](https://www.ibm.com/support/pages/node/1140196)
- When only one tablespace is damaged (e.g., container files corrupted at the file-system level), this technote shows how to recover just that tablespace while the database stays online and other tables remain available.
- It walks through an online backup, an online tablespace restore, and a tablespace-level rollforward to end of logs, with actual command output.

### 3. [Hands-on example for rebuilding(restoring) selected table spaces](https://www.ibm.com/support/pages/hands-example-rebuildingrestoring-selected-table-spaces)
- The manual does not show how to restore only a subset of tablespaces, especially with incremental backups.
- This technote covers both cases with actual output: `RESTORE ... REBUILD WITH TABLESPACE (...)` from a full backup, and restoring full + incremental images in the order given by `db2ckrst`, followed by rollforward.
- Useful for bringing critical tablespaces online first during an outage, or for building a test environment with only the needed tablespaces.

<br>
<br>

## 3. Customer migration project
- Db2 Oracle compatibility mode does not behave exactly the same as Oracle. This was very critical because it involved numeric data types and calculations for banking customers, where a tiny error could cause incorrect precision in customers' money. It is directly tied to "Oracle to Db2 migration," which was critical to Db2 revenue.
- Thus, I reproduced the customers' scenarios in both environments and shared the command-line output in the technotes so that customers can clearly see the differences and test them by themselves.


### 1. [Approximation error in decimal data type conversion in oracle mode](https://www.ibm.com/support/pages/approximation-error-decimal-data-type-conversion-oracle-mode)
- In Oracle compatibility mode, converting DOUBLE to DECIMAL can show an approximation error that Db2 mode does not: `decimal(double(0.1),31,20)` returns `0.10000000000000001000` in Oracle mode vs `0.10000000000000000000` in Db2 mode.
- The difference comes from Oracle mode following the `DECFLT_ROUNDING` database configuration.

### 2. [Decimal data type conversion differences between DB2 ORACLE mode and ORACLE](https://www.ibm.com/support/pages/decimal-data-type-conversion-differences-between-db2-oracle-mode-and-oracle)
- Even with `DB2_COMPATIBILITY_VECTOR=ORA`, decimal rounding does not match Oracle: Db2 follows `decflt_rounding` (default ROUND_HALF_EVEN) while Oracle uses ROUND_HALF_UP.
- Example: converting 12.345 to DECIMAL(5,2) returns 12.34 in Db2 but 12.35 in Oracle.

### 3. [Decimal data type conversion differences between db2 and oracle mode](https://www.ibm.com/support/pages/decimal-data-type-conversion-differences-between-db2-and-oracle-mode)
- When converting FLOAT/DOUBLE to DECIMAL(p,s), Db2 mode truncates the digits beyond the scale, while Oracle mode rounds them according to `DECFLT_ROUNDING`.
- Example: `decimal(0.813148571428571,12,6)` returns 0.813148 in Db2 mode but 0.813149 in Oracle mode.

### 4. [The division result form in ora mode could be different from Oracle](https://www.ibm.com/support/pages/division%C2%A0result-form-ora-mode-could-be%C2%A0different-oracle)
- In Oracle compatibility mode, a division result can be returned in exponent form: `values (18964/1.1)` returns `1.724E+4` in Db2, while Oracle returns `17240`.



<br>



<br>

## 4. Deep dive
- I explained to customers some exceptional and questionable product behaviors that are not documented in the official Db2 manual. Because some of these behaviors are critical in production systems, I wrote the following technotes after fully reproducing them and confirming them with the development team.


### 1. [Collecting data: DB2 Deadlocks](https://www.ibm.com/support/pages/collecting-data-db2-deadlocks)
- Explains what data to collect for troubleshooting Db2 deadlock problems before contacting IBM Support.
- The full document requires an IBM login.

### 2. [Collecting data: DB2 lock timeouts](https://www.ibm.com/support/pages/collecting-data-db2-lock-timeouts)
- Explains how to collect data for lock timeouts (SQL0911N RC 68) to find which lock holder caused them.
- Covers the locking event monitor (`CREATE EVENT MONITOR ... FOR LOCKING`) with `mon_locktimeout`, and formatting the result with `db2evmonfmt`.
- Lists what to send to IBM Support: formatted event data, `db2exfmt` output, `db2look` DDL, and `db2support`.

### 3. [Connection reset after "Refresh Server List" by enableSysplexWLB](https://www.ibm.com/support/pages/connection-reset-after-refresh-server-list-enablesysplexwlb)
- With `enableSysplexWLB=true`, a Java application's connection can be reset after the JDBC driver logs "Refresh Server List", even if the next SQL runs on the same member.
- Confirmed as the current WLB design through JDBC traces and source review; increasing `db2.jcc.maxRefreshInterval` reduces the resets, at the cost of slower WLB member updates.

### 4. [Online Index Creation may be slower in 11.5 pureScale](https://www.ibm.com/support/pages/online-index-creation-may-be-slower-115-purescale)
- This is working as designed. Online index creation requires additional processing overhead compared with CREATE INDEX with `DB2_INDEX_CREATE_ALLOW_WRITE=OFF`. The customer complained about the design, so I explained the reason.

### 5. [Possibility of high CPU by db2diag](https://www.ibm.com/support/pages/possibility-high-cpu-db2diag)
- Running several `db2diag` commands concurrently (e.g., 8 from a script) can drive CPU to 100%; db2diag uses more CPU than grep/awk, especially on hosts with few cores.
- Provides reference CPU data so customers can test db2diag in their own environment before using it in monitoring scripts.

### 6. ["sqlri_ddl_common: unexpected sqlcode for DDL!" when revoking role from a user](https://www.ibm.com/support/pages/sqlriddlcommon-unexpected-sqlcode-ddl-when-revoking-role-user)
- After upgrading from Db2 v9.7, revoking a role from a user can fail with SQL0901N "sqlri_ddl_common: unexpected sqlcode for DDL!".
- Caused by orphan rows in the system catalog, which must be removed with `db2cleancat` through IBM Support.

### 7. [Why may admin_move_table get SQL2102N RC 33 during its parallel executions?](https://www.ibm.com/support/pages/why-may%C2%A0adminmovetable-get-sql2102n-rc-33-during-its-parallel-executions)
- This is working as designed because ADMIN_MOVE_TABLE uses a serialized code path. I reproduced and confirmed this restriction.

### 8. [db2haicu hang at 'Adding HADR database ... to the domain' in primary database with DB2 V11.1 and RHEL 7.2-7.4](https://www.ibm.com/support/pages/db2haicu-hang-adding-hadr-database-domain-primary-database-db2-v111-and-rhel-72-74)
- On RHEL 7.2-7.4 with Db2 V11.1, db2haicu hangs at "Adding HADR database ... to the domain" on the primary, with "hadms: Cannot find kernel module" in /var/log/messages.
- Cause: RSCT looks for `softdog.ko`, but RHEL ships it compressed as `softdog.ko.xz`; fixed by the RSCT efix for APAR IJ00283.

### 9. [Why is the UDI from "db2pd -tcbstats" 4294967295?](https://www.ibm.com/support/pages/node/6339047)
- This is working as designed. If you delete a table, its UDI column value is reported as 4294967295 in `db2pd -tcbstats` output.

### 10. [tsprrpcap instead of tsprinquiry in AIX for enabling SCSI-3 PR for DB2 pureScale Feature.](https://www.ibm.com/support/pages/node/1140544)
- On AIX, the pureScale SCSI-3 PR setup step using `tsprinquiry` fails with "not found" because the command does not exist on AIX.
- Use `/usr/lpp/mmfs/bin/tsprrpcap <disk>` instead and check for `Write_Exclusive_All_Registrants`; if supported, the prcapdevices step can be skipped.

### 11. ["CATALOG STORAGE ACCESS" is only supported under Linux only](https://www.ibm.com/support/pages/catalog-storage-access-only-supported-under-linux-only)
- On AIX, `CATALOG STORAGE ACCESS` returns DB20000I (success) but `LIST STORAGE ACCESS` shows nothing, because the command is supported on Linux only.

### 12. [Many 'sqlpshrScanClose, probe:90444' db2diag.log message on v11.1m3fp3 and v11.1m3if1](https://www.ibm.com/support/pages/many-sqlpshrscanclose-probe90444-db2diaglog-message-v111m3fp3-and-v111m3if1)
- Db2 v11.1m3fp3 and v11.1m3if1 can flood db2diag.log with "sqlpshrScanClose, probe:90444" errors.
- These are false error messages that can be ignored; fixed in v11.1m3if2 and v11.1m4fp4.

### 13. [db2fcmr and db2fcms are always one in purescale regardless of FCM_PARALLELISM](https://www.ibm.com/support/pages/db2fcmr-and-db2fcms-are-always-one-purescale-regardless-fcmparallelism)
- In pureScale, the number of db2fcmr/db2fcms EDUs stays at one regardless of `FCM_PARALLELISM`, unlike DPF where it changes with the setting.
- Tracked by APAR IT24048 (planned for v11.1 Mod 4 FP4).

### 14. [Why stmt_exec_time is larger than actual execution time?](https://www.ibm.com/support/pages/why-stmtexectime-lager-actual-execution-time)
- `stmt_exec_time` in `MON_GET_PKG_CACHE_STMT` can be much larger than the elapsed time because it sums the execution time of all agents working on the statement in parallel execution.
- Use `act_exec_time` to get the elapsed time regardless of agent count.

### 15. [Errors related to encryption files](https://www.ibm.com/support/pages/errors-related-encryption-files)
- Shows the errors when the keystore or stash file of an encrypted database is lost: SQL1728N (RC 2/3) on connect, and SQL1730N if an empty keystore is recreated, because the master key label no longer exists.
- Key message: the keystore must be kept securely; without it the encrypted database cannot be opened.

### 16. [Allocated Shared Sort Heap size is reported in MON_GET_DATABASE, NOT in database snapshot](https://www.ibm.com/support/pages/allocated-shared-sort-heap-size-reported-mongetdatabase-not-database-snapshot)
- Shared sort heap size differs by tool: the database snapshot and `db2mtrk` report 2,359,296 bytes, while `SYSIBMADM.SNAPDB` and `MON_GET_DATABASE` report 4 pages.
- Explains the difference and recommends `SORT_SHRHEAP_ALLOCATED` in `MON_GET_DATABASE`, since SNAPDB/SNAP_GET_DB are deprecated.

### 17. [Only temp tablespaces are "Offline and not accessible" state when instance user cannot access the /tmp](https://www.ibm.com/support/pages/only-temp-tablespaces-are-offline-and-not-accessible-state-when-instance-user-cannot-access-tmp)
- If the instance user has no read/write/execute permission on /tmp, temporary tablespaces (e.g., TEMPSPACE1) go into state 0x4000 ("Offline and not accessible"), and dropping/re-creating them does not help.

### 18. [Negative SQLCODE is not always exception in error handler in SQL procedures](https://www.ibm.com/support/pages/db2-sql-procedure-handler-does-not-treat-negative-sqlcode-eg-sql2211n-sqlexception-%E2%80%93-use-sqlstate-capture-sqlwarning)
- In an SQL procedure, `CONTINUE HANDLER FOR SQLEXCEPTION` does not catch some negative SQLCODEs such as SQL2211N, because they are classified as warnings.
- Use a SQLWARNING handler with SQLSTATE to capture them.

### 19. [IN EXTREMELY RARE CASES DB2 INSTANCE MAY TRAP WITH SIGSEGV ON AIX IN STACK UNWIND CODE](https://www.ibm.com/support/pages/extremely-rare-cases-db2-instance-may-trap-sigsegv-aix-stack-unwind-code)
- In extremely rare cases on AIX, db2sysc can trap with SIGSEGV while dumping thread stacks for `db2pd -stack` or `db2pd -dump`, which can bring the instance down (ADM0503C).
- Fixed by APAR IT15496 (v9.8) and IT16593 (v10.5); no APAR for v9.7.

### 20. [How to drop the table when APAR IC87147 is hit.](https://www.ibm.com/support/pages/how-drop-table-when-apar-ic87147-hit)
- In Db2 9.7 FP7 and earlier, after altering a column with a timestamp default, SELECT on the table can fail with SQL0901N ("bad Default"), as described in APAR IC87147.
- db2dart/db2cat alone cannot fix it; with IBM Support, regenerate the catalog definition, then export the data and drop/re-create the table.

### 21. [how to set current optimization profile on a per connection basis](https://www.ibm.com/support/pages/how-set-current-optimization-profile-connection-basis)
- Shows how to apply an optimization profile to every connection automatically: create a procedure that sets the current optimization profile and register it in `CONNECT_PROC`.

### 22. [tb_break tool to check CM tiebreaker for purescale](https://www.ibm.com/support/pages/node/1140538)
- Shows how to manually verify that the pureScale CM tiebreaker disk works, using the RSCT `tb_break` tool.
- Test flow: stop Db2 on all hosts, reserve the disk from one host with `tb_break -l`, confirm another host is denied, then release it with `-u`.
