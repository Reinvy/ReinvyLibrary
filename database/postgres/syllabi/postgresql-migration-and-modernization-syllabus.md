---
title: "PostgreSQL Migration and Modernization Syllabus"
description: "A 12-week specialization on moving production workloads from Oracle, SQL Server, and MySQL to PostgreSQL — assessment and inventory, schema and type conversion, procedural code rewrites, replication-based cutover, data parity validation, and post-migration performance re-tuning."
category: "database"
technology: "postgres"
difficulty: "advanced"
type: "syllabus"
locale: "en"
---

# PostgreSQL Migration and Modernization Syllabus

## Overview

Most PostgreSQL curricula teach you how to build on an empty database. Real careers are often spent on the opposite problem: a fifteen-year-old Oracle schema with 3,400 objects, two hundred PL/SQL packages, and a finance team that will notice a rounding difference before the day is over — and you have to land it on PostgreSQL without breaking payroll.

This 12-week specialization covers heterogeneous migration end to end: deciding whether and how to move, inventorying what actually exists, converting schema and procedural code, moving the data without losing a row, validating equivalence instead of hoping, cutting over with a rollback path, and re-tuning the workload once it runs on a different optimizer. The curriculum is deliberately not about in-place `pg_upgrade` or schema-change mechanics on PostgreSQL itself — those are prerequisites. It is about the vendor-to-vendor problem: dialect translation, subtle semantic differences, and the project management that keeps a migration from turning into a rewrite.

Each week pairs a design lecture with a lab against a seeded legacy sample schema (Oracle HR-style and a T-SQL order-entry database) so every technique is practiced against something that behaves like production rather than described in the abstract. The capstone is a full migration rehearsal with a written cutover runbook.

## Curriculum

### Week 1: Migration Strategy and the Business Case

- **Deciding to migrate**
  - Licensing, support lifecycle, and total cost of ownership
  - Capability gaps and features you would gain or lose
  - Build versus migrate versus replatform `pg_dump` output
- **Migration patterns**
  - Big bang, phased by module, dual-run, and strangler fig
  - Choosing a pilot workload with the best risk-to-signal ratio
  - Success criteria, rollback budget, and go/no-go gates
- **Program structure**
  - Workstreams: schema, data, code, application, operations
  - Estimating effort from object counts and complexity classes

### Week 2: Discovery, Inventory, and Compatibility Audit

- **Automated discovery**
  - Reading Oracle data dictionary views and SQL Server DMVs
  - Extracting MySQL `information_schema` metadata
  - Building an object inventory with row counts, sizes, and dependencies
- **Dependency and risk analysis**
  - Mapping object dependency graphs and circular references
  - Scoring risk by object type, data volume, and business criticality
  - Detecting unsupported or semi-supported features early
- **Compatibility report**
  - What converts automatically, what needs rewriting, what cannot move
  - Reviewing the report with stakeholders and freezing scope

### Week 3: Schema and Data Type Conversion

- **Type mapping decisions**
  - `NUMBER` and `NUMBER(p,s)` to `numeric`, `integer`, or `bigint`
  - `VARCHAR2`, `NVARCHAR`, `CHAR` padding semantics and trailing spaces
  - `DATE`, `TIMESTAMP`, and `TIMESTAMP WITH TIME ZONE` mapping
  - `CLOB`, `BLOB`, `RAW`, and `XMLTYPE` equivalents
- **Structural conversion**
  - Sequences and identity columns, including cache and cycle behavior
  - Primary keys, foreign keys, check constraints, and deferrable rules
  - Partitioned tables, subpartitions, and index-organized tables
  - Views, materialized views, and synonyms replaced by schemas and search paths
- **Stored code inventory**
  - Triggers, packages, standalone procedures, and jobs scheduled in the database
  - Deciding which logic belongs in the database at all

### Week 4: Automating Conversion with Ora2Pg, pgloader, and SCT

- **Tool landscape**
  - Ora2Pg for Oracle, pgloader for MySQL and flat files
  - AWS Schema Conversion Tool and SQLines for assessment and translation
  - Where tools earn their keep and where hand-written SQL still wins
- **Driving the conversion**
  - Configuration files, type-mapping overrides, and action filters
  - Generating DDL, converting procedural code, and producing assessment reports
- **Managing the output**
  - Versioning generated SQL as reviewable artifacts in Git
  - CI checks that re-convert the schema on every change
  - Tracking conversion coverage as a percentage, not a feeling

### Week 5: Dialect Translation and Semantic Traps

- **Query dialect translation**
  - Oracle `NVL`, `DECODE`, `CONNECT BY` hierarchical queries to recursive CTEs
  - `ROWNUM` and `FETCH FIRST` to `LIMIT` and `OFFSET`
  - SQL Server `TOP`, `ISNULL`, `GETDATE()`, `APPLY` to `LATERAL`
  - MySQL `GROUP_CONCAT` to `string_agg`, `ON DUPLICATE KEY UPDATE` to `ON CONFLICT`
- **Semantic differences that silently change results**
  - Empty string versus `NULL`, and what that does to `WHERE` clauses
  - Case sensitivity: unquoted identifiers folding to lowercase
  - Implicit conversion and collation ordering differences
  - Numeric division, rounding, and date arithmetic behavior
- **Exception handling**
  - `NVL2`, `MERGE` variants, and vendor-specific analytic functions
  - Rewriting vendor-style outer joins written with the `(+)` operator

### Week 6: Procedural Code Rewrite and Testing

- **PL/SQL to PL/pgSQL**
  - Packages to schemas with functions, and package state replacement
  - `DBMS_OUTPUT` to `RAISE NOTICE`, exceptions and error codes
  - Missing autonomous transactions and the patterns that replace them
  - Transaction control inside procedures and function volatility
- **T-SQL and MySQL stores**
  - `@@ROWCOUNT` and `GET DIAGNOSTICS`, temp tables and table variables
  - Cursor patterns, `WHILE` loops, and set-based rewrites
  - Triggers: row-level versus statement-level behavior
- **Testing converted logic**
  - Unit tests with `pgTAP` for every ported routine
  - Golden input and output pairs extracted from the legacy system
  - Benchmarking the rewrite before cutting over any business process

### Week 7: Bulk Data Movement

- **Loading strategy**
  - `COPY` versus `pgloader`, parallelism, and batching by partition
  - Dropping and rebuilding constraints and indexes around the load
  - Unlogged tables as a staging shortcut and their durability trade-off
- **Data fidelity**
  - Character encoding, `LATIN1` migrations, and trailing-space cleanup
  - Large objects and binary columns, including streaming extraction
  - Timestamp timezone assumptions and precision loss
- **Verification during load**
  - Row counts per table, hash totals, and sampling comparisons
  - Reject files and reprocessing failed rows
  - Sustainable load rates and restartability of a broken load

### Week 8: Incremental Sync and Zero-Downtime Cutover

- **Keeping the target current**
  - Logical replication subscriptions into PostgreSQL
  - Change data capture from Oracle, SQL Server, and MySQL via `Debezium`
  - ETL catch-up jobs, watermark columns, and duplicate handling
- **Cutover design**
  - Planned downtime window versus continuous migration with replication
  - Sequence synchronization and final delta replay
  - Connection string, DNS, and pooler cutover with a blue-green posture
- **Rollback and rehearsal**
  - Rollback criteria, expiry, and the legacy system's keep-alive period
  - Rehearsal discipline: at least two full cutovers on production-sized data
  - Communication plans and decision gates during the freeze

### Week 9: Validation, Parity, and Acceptance

- **Functional equivalence**
  - Comparing query results between engines on a golden query set
  - Report and aggregate reconciliation with tolerances
  - Application-level contract and integration tests against the new database
- **Data parity checks**
  - Row-level checksums, per-column aggregates, and null-pattern comparison
  - Boundary data: empty strings, trailing spaces, `NULL` versus zero
  - Auditing rejected rows and deciding their business disposition
- **Sign-off**
  - Acceptance criteria agreed before the cutover, not after
  - Documented known differences and their owners

### Week 10: Performance Re-Tuning After Migration

- **Why plans change**
  - Optimizer differences, statistics, and cost model assumptions
  - Oracle hints and SQL Server query hints that no longer exist
  - Comparing execution plans between engines and reading PostgreSQL `EXPLAIN`
- **Index and statistics work**
  - Translating index strategies, bitmaps, and function-based indexes
  - Extended statistics, `default_statistics_target`, and correlation
  - Partial and covering indexes with `INCLUDE`
- **Workload validation**
  - Benchmarking with `pgbench` and replaying production-like traces
  - Connection pooling with PgBouncer and pool size tuning
  - Autovacuum, bloat, and write-path tuning for a migrated OLTP schema

### Week 11: Application and Operations Modernization

- **Application changes**
  - Driver differences, prepared statements, and transaction semantics
  - ORM and query-builder compatibility, identifier casing, and returning clauses
  - Replacing vendor features with extensions: PostGIS, `pg_trgm`, `pgcrypto`
  - Migrating jobs, reports, and scheduler artifacts out of the old database
- **Operational readiness**
  - Roles, grants, and row-level security replacing legacy privilege models
  - Backup, restore, point-in-time recovery, and replication for the new cluster
  - Monitoring, alerting, and a decommission plan for the legacy system

### Week 12: Capstone — Full Migration Rehearsal

- **End-to-end rehearsal**
  - Assessment report, converted schema, loaded data, and cutover executed
  - Validation report with parity evidence and known-differences register
  - Tuning notes with before-and-after measurements
- **Runbook and handover**
  - Cutover runbook with steps, owners, timings, and abort points
  - Rollback plan with tested triggers and an explicit expiry
  - Post-migration review and legacy decommission checklist

## Final Project

Learners migrate a realistic legacy sample database from Oracle or SQL Server to PostgreSQL and deliver a complete, rehearsable migration package:

1. An assessment report with an object inventory, risk scoring, and a migration strategy justified in writing.
2. A converted PostgreSQL schema with documented type-mapping decisions and constraint parity.
3. At least five ported procedural routines, each covered by a `pgTAP` test.
4. A reproducible data load that moves at least five million rows and verifies parity with row counts and checksums.
5. A cutover plan with an incremental-sync mechanism, rollback criteria, and a timed rehearsal log.
6. A validation report listing every known behavioral difference and its accepted disposition.
7. A post-migration tuning report comparing key query latency before and after, with the indexes and settings that changed.

## Assessment Criteria

- **Assignments**: Weekly labs (weeks 1–11) are graded on correctness of the converted artifacts, evidence produced for parity checks, and the quality of written decisions. Each lab must run against the provided sample schema.
- **Final Project**: The capstone is evaluated on the completeness of the migration package, whether the cutover can be re-run from the runbook by another engineer, the rigor of the validation evidence, and the realism of the rollback plan.
- **Quizzes**: Two short quizzes cover dialect translation traps and the semantic differences between engines that silently change query results.

## References

- [PostgreSQL Documentation](https://www.postgresql.org/docs/current/)
- [PostgreSQL Wiki — Oracle to PostgreSQL Conversion](https://wiki.postgresql.org/wiki/Oracle_to_Postgres_Conversion)
- [Ora2Pg Documentation](https://ora2pg.darold.net/)
- [pgloader Documentation](https://pgloader.readthedocs.io/en/latest/)
- [AWS Schema Conversion Tool User Guide](https://docs.aws.amazon.com/SCT/latest/userguide/)
- [pgTAP — Unit Testing for PostgreSQL](https://pgtap.org/)
- [Debezium Documentation](https://debezium.io/documentation/)
- [SQLines — SQL Dialect Translation](https://www.sqlines.com/)
