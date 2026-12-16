# My Published Db2LUW Defect List
Last modified: December 16, 2026

A list of Db2 for Linux, UNIX and Windows defects that I raised and that were published by IBM.

- Only defects with a public IBM document are listed (45 issues: 5 Known Issues and 52 APARs).
- Newer defects are published as Known Issues (KI) with a DT number only, without an APAR number.
- APARs with the same title are grouped in one row, one line per Db2 version.
- Titles are as published in the IBM documents. Each DT number links to the official IBM document.

| # | Title | APAR or KI (Db2 version) · Official IBM document |
|---|---|---|
| 1 | DBMS_LOCK_ALLOCATED table maintenance: index and expired row deletion | KI (12.1, 11.5) · [DT497295](https://www.ibm.com/mysupport/s/defect/aCIgJ000000HuXFWA0/dt497295) · Open |
| 2 | SELECT DISTINCT or GROUP BY on VARCHAR Column of Columnar Table Returns Trailing Spaces | KI (12.1) · [DT475691](https://www.ibm.com/mysupport/s/defect/aCIgJ000000Fw8XWAS/dt475691) |
| 3 | Slow CF failover in the purescale with pacemaker when the mmfsd from primary CF is killed | KI (12.1) · [DT469764](https://www.ibm.com/mysupport/s/defect/aCIgJ000000DNy5WAG/dt469764) |
| 4 | The db2prereqcheck in db2support check all previous mod packs/fix packs | KI (12.1, 11.5) · [DT458483](https://www.ibm.com/mysupport/s/defect/aCIgJ0000008ZILWA2/dt458483) |
| 5 | A LOAD operation cannot be forced when the LOAD COPY path encounters the disk full in a partitioned database | KI (12.1, 11.5) · [DT453994](https://www.ibm.com/mysupport/s/defect/aCIgJ0000006epBWAQ/dt453994) |
| 6 | SQL2731N WHEN AN INPUT FILE SIZE OF ZLOAD IS BIGGER THAN 4GB | IT31498 (11.5) · [DT146264](https://www.ibm.com/mysupport/s/defect/aCI3p000000k9uR/dt146264)<br>IT31497 (11.1) · [DT146806](https://www.ibm.com/mysupport/s/defect/aCI3p000000kAOb/dt146806) |
| 7 | TABLESPACE CONTAINERS COULD BE DELETED WHEN A STORAGE GROUP EXIST ON DBPATH | IT30278 (11.1) · [DT146669](https://www.ibm.com/mysupport/s/defect/aCI3p000000k9pa/dt146669) |
| 8 | PAUSED-REORG RECORD IS REMOVED IN DB2PD -REORG BY REORG PAUSE COMMAND ON THE SAME TABLE IN PURESCALE | IT27061 (11.1) · [DT159387](https://www.ibm.com/mysupport/s/defect/aCI3p000000kGCF/dt159387) |
| 9 | SQL0332N AFTER ALTERING COLUMN LENGTH | IT24525 (10.5) · [DT008822](https://www.ibm.com/mysupport/s/defect/aCI0z00000000by/dt008822) |
| 10 | SQL STATEMENT CONTAINING UNION ALL WITH JOINS ON MISMATCH DATA TYPES MIGHT FAIL IN DPF WITH A SQL0901 ERROR | IT23578 (11.1) · [DT146786](https://www.ibm.com/mysupport/s/defect/aCI3p000000kAWo/dt146786) |
| 11 | CONNECTION HANG ON V10.5FP8 ONLY ON SOLARIS WITH SPARC64-X | IT20303 (10.5) · [DT158220](https://www.ibm.com/mysupport/s/defect/aCI3p000000kFDr/dt158220) |
| 12 | 'START HADR AS STANDBY' OPERATION MAY FAIL WITH SQL1776N RC=7 DURING REINTEGRATION IN PURESCALE | IT19560 (10.5) · [DT157946](https://www.ibm.com/mysupport/s/defect/aCI3p000000kFfk/dt157946) |
| 13 | DB2 MAY ISSUE SQL0119N WHEN REFERENCING A CORRELATED COLUMN INSIDE A SCALAR AGGREGATE FUNCTION | IT19202 (11.1) · [DT157525](https://www.ibm.com/mysupport/s/defect/aCI3p000000kF0g/dt157525)<br>IT19203 (10.5) · [DT159818](https://www.ibm.com/mysupport/s/defect/aCI3p000000kGFF/dt159818) |
| 14 | DEADLATCHing during multiple index info pages creation in PureScale | IT17023 (11.1) · [DT157592](https://www.ibm.com/mysupport/s/defect/aCI3p000000kEjj/dt157592) |
| 15 | REMOVE THE SETTING OF DB2INSTDEF | IT16602 (11.1) · [DT157762](https://www.ibm.com/mysupport/s/defect/aCI3p000000kFb4/dt157762) |
| 16 | JOIN-CONDITION RETURNS SQLCODE -338 WHEN TABLE FROM IMPLICIT CROSS JOIN IS REFERENCED | IT16271 (11.1) · [DT157229](https://www.ibm.com/mysupport/s/defect/aCI3p000000kEd6/dt157229) |
| 17 | DB2 MIGHT PRODUCE INCORRECT RESULT WHEN EXECUTING QUERY WITH UNION AND MULTIPLE BASE TABLES | IT15033 (10.5) · [DT157667](https://www.ibm.com/mysupport/s/defect/aCI3p000000kF2t/dt157667) |
| 18 | ENV_CF_SYS_RESOURCES ADMINISTRATIVE VIEW - GET CLUSTER CACHING FACILITY SYSTEM RESOURCE INFORMATION | IT14906 (10.5) · [DT157213](https://www.ibm.com/mysupport/s/defect/aCI3p000000kFKN/dt157213) |
| 19 | DB2CLUSTER -CLEAR -ALERT FAILS TO CLEAR EXISTING ALERT FILES ON THE INSTANCE SHARED FILE SYSTEM | IT14504 (10.5) · [DT157843](https://www.ibm.com/mysupport/s/defect/aCI3p000000kFUx/dt157843) |
| 20 | WHEN ROLLING BACK LOCAL AND GLOBAL SAVEPOINTS, THE MONITOR DOES NOT SHOW ANY ROLLBACK STATUS AT ALL | IT12119 (10.5) · [DT156660](https://www.ibm.com/mysupport/s/defect/aCI3p000000kEwC/dt156660) |
| 21 | LOAD WITH ^M CHARACTER FAILS AND RETURNS SQL2038N IN DPF. | IT10827 (10.5) · [DT155749](https://www.ibm.com/mysupport/s/defect/aCI3p000000kEhz/dt155749) |
| 22 | GRANT STATEMENT IS NOT FOUND IN DB2LOOK RESULT UNDER ORACLE MODE DATABASE WHEN -A OPTION IS USED | IT10551 (10.5) · [DT155731](https://www.ibm.com/mysupport/s/defect/aCI3p000000kEIH/dt155731) |
| 23 | DROPPING EXCEPTION TABLE DURING A LOAD MAY CAUSE DATABASE DOWN. | IT09641 (9.7) · [DT155639](https://www.ibm.com/mysupport/s/defect/aCI3p000000kDWB/dt155639) |
| 24 | EXCESSIVE DUMPING FROM SQLILATCHPINNED() ON NON-SEVERE ERROR RC | IT07513 (10.5) · [DT156008](https://www.ibm.com/mysupport/s/defect/aCI3p000000kEoC/dt156008) |
| 25 | SOME 'MON_GET_XXXXX()' ROUTINES PERFORMANCE WILL DECREASE BASED ON THE NUMBER OF TABLESPACES | IT07344 (10.5) · [DT009640](https://www.ibm.com/mysupport/s/defect/aCI0z000000PKEX/dt009640) |
| 26 | ROUND AND TRUNCATE FUNCTIONS WITH DB2_COMPATIBILTY_VECTOR=ORA GIVES EXPONENT RESULT FORM FOR CALCULATION. | IT06107 (10.5) · [DT155469](https://www.ibm.com/mysupport/s/defect/aCI3p000000kEbm/dt155469) |
| 27 | ROUND_HALF_UP FOR DECFLT_ROUNDING WITH ORA COMPATIBILITY WILL CAUSE SQL0433N | IT05880 (10.5) · [DT156874](https://www.ibm.com/mysupport/s/defect/aCI3p000000kFC9/dt156874) |
| 28 | CONFIGURED_CF_MEM_SIZE IN MON_GET_CF FUNCTION RETURNS WRONG VALUES. | IT04145 (10.5) · [DT155038](https://www.ibm.com/mysupport/s/defect/aCI3p000000kE8g/dt155038) |
| 29 | A QUERY MAY HIT -901 ERROR WHEN IT CONTAINS PREDICATE COL=NULL | IT03676 (9.7) · [DT154992](https://www.ibm.com/mysupport/s/defect/aCI3p000000kE9V/dt154992) |
| 30 | MERGE STATEMENT WITH PARAMETER MARKER AS SOURCE RETURNS SQL0901N UNDER CERTAIN CONDITIONS | IT02178 (10.5) · [DT111844](https://www.ibm.com/mysupport/s/defect/aCI3p000000PQ4d/dt111844) |
| 31 | QUERY EXECUTION FAILS WITH -901 REASON "(LIKE: SEARCH PATTERN STRUCTURE IS NULL)" | IT01488 (10.5) · [DT154091](https://www.ibm.com/mysupport/s/defect/aCI3p000000kDGl/dt154091) |
| 32 | CRASH/TRAP/CORE IN OCISESSIONGET() WHEN A CONNECTION IS ACTIVATED FROM THE IDLE SESSION POOL | IC99799 (10.1) · [DT154736](https://www.ibm.com/mysupport/s/defect/aCI3p000000kEJs/dt154736) |
| 33 | A newline character in DB2ENVLIST will result in an infinite loop when accessed by the REG_VARIABLES view causing high cpu. | IC97941 (9.7) · [DT153888](https://www.ibm.com/mysupport/s/defect/aCI3p000000kDd0/dt153888) |
| 34 | FLOATING POINT TO DECIMAL CONVERSION IN ORA MODE CAN RESULT IN LESS ACCURATE RESULTS FOR NUMBERS WITH LARGE SCALE | IC96938 (9.7) · [DT153813](https://www.ibm.com/mysupport/s/defect/aCI3p000000kDVk/dt153813) |
| 35 | CLI0106E ERROR OCCURS DUE TO PHYSICAL NETWORK TIMEOUT BY LONG IDLE TIME | IC95642 (10.1) · [DT152936](https://www.ibm.com/mysupport/s/defect/aCI3p000000kDEn/dt152936) |
| 36 | THE GLOBAL FEDERATED SNAPSHOTS WILL FAIL IF FEDERATED APPLICATIONS EXIST ON MORE THAN ON MEMBER IN DPF AND SD ENVIRONMENTS. | IC87633 (10.1) · [DT153587](https://www.ibm.com/mysupport/s/defect/aCI3p000000kDA2/dt153587) |
| 37 | REORG INFORMATION GETS CLEARED ON EXECUTION OF SQLRLADMINGETTABINFO VIEW | IC88435 (9.5) · [DT153608](https://www.ibm.com/mysupport/s/defect/aCI3p000000kD6g/dt153608) |
| 38 | A PRECOMPILER GIVES OUT THE ERROR -1024 EVEN IF CONNECTION IS SUCCESSFULLY MADE, WHEN CUSTOMER USE "WLB TAG" IN DB2DSDRIVER.CFG | IC90708 · [DT171017](https://www.ibm.com/mysupport/s/defect/aCI3p000000kL1g/dt171017) |
| 39 | MISSING DEPENDENCIES FROM THE DB2 PARTITION RESOURCES TO THE PUBLIC NETWORK EQUIVALENCY | IC91667 (10.1) · [DT152163](https://www.ibm.com/mysupport/s/defect/aCI3p000000kCcg/dt152163) |
| 40 | TSA AUTOMATED HADR DATABASE DOES NOT FAILOVER AFTER UNPLUGGING PUBLIC NETWORK CABLE FROM THE PRIMARY SERVER | IC95313 (10.5) · [DT152733](https://www.ibm.com/mysupport/s/defect/aCI3p000000kDKC/dt152733)<br>IC91816 (10.1) · [DT152256](https://www.ibm.com/mysupport/s/defect/aCI3p000000kCr6/dt152256)<br>IC94057 (9.7) · [DT152476](https://www.ibm.com/mysupport/s/defect/aCI3p000000kCqY/dt152476) |
| 41 | TAKEOVER DOES NOT OCCUR AFTER CHANGING LOGPATH IN THE STANDBY | IC92691 (9.7) · [DT152378](https://www.ibm.com/mysupport/s/defect/aCI3p000000kDM7/dt152378) |
| 42 | IMPROVE PERFORMANCE OF DB2DART WHEN RUN DURING FODC DATA COLLECTION | IC92686 (9.7) · [DT152377](https://www.ibm.com/mysupport/s/defect/aCI3p000000kDM2/dt152377) |
| 43 | 'PARAMETER STYLE GENERAL WITH NULLS' CLAUSE IS EXTRACTED WRONGLY BY DB2LOOK | IC95390 (10.5) · [DT152803](https://www.ibm.com/mysupport/s/defect/aCI3p000000kDXZ/dt152803)<br>IC92760 (10.1) · [DT152393](https://www.ibm.com/mysupport/s/defect/aCI3p000000kD4P/dt152393)<br>IC92759 (9.8) · [DT152392](https://www.ibm.com/mysupport/s/defect/aCI3p000000kDMW/dt152392)<br>IC92758 (9.7) · [DT152391](https://www.ibm.com/mysupport/s/defect/aCI3p000000kD3W/dt152391)<br>IC92725 (9.5) · [DT156234](https://www.ibm.com/mysupport/s/defect/aCI3p000000kEpB/dt156234) |
| 44 | THE GRANT COMMAND FOR THE PROCEDURE IS NOT COLLECTED WHEN WE ISSUE THE DB2LOOK COMMAND. | IC95401 (10.5) · [DT152811](https://www.ibm.com/mysupport/s/defect/aCI3p000000kCsj/dt152811)<br>IC92764 (10.1) · [DT152396](https://www.ibm.com/mysupport/s/defect/aCI3p000000kDEJ/dt152396)<br>IC92763 (9.8) · [DT152395](https://www.ibm.com/mysupport/s/defect/aCI3p000000kCuP/dt152395)<br>IC92762 (9.7) · [DT152394](https://www.ibm.com/mysupport/s/defect/aCI3p000000kCPc/dt152394)<br>IC92726 (9.5) · [DT156235](https://www.ibm.com/mysupport/s/defect/aCI3p000000kDyt/dt156235) |
| 45 | ADMIN_CMD GIVES OUT ONE-DIGIT NUMBER OF OPERATION ID AND ADMIN_REMOVE_MSGS FAILED WITH SQL1156N | IC93887 (9.7) · [DT149637](https://www.ibm.com/mysupport/s/defect/aCI3p000000kBmJ/dt149637) |
